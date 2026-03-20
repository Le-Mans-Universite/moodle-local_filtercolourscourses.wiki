# Filter COLOURS Courses – Documentation

## Table of Contents

- [1. Overview](#1-overview)
- [2. How the Plugin Works](#2-how-the-plugin-works)
  - [2.1 Main Steps](#21-main-steps)
- [3. Features](#3-features)
- [4. Installation](#4-installation)
  - [4.1 Install the Plugin](#41-install-the-plugin)
- [5. Configuration](#5-configuration)
  - [5.1 Plugin Settings](#51-plugin-settings)
  - [5.2 Custom Fields Setup](#52-custom-fields-setup)
  - [5.3 JavaScript Integration](#53-javascript-integration)
  - [5.4 Renderer Extension Integration](#54-renderer-extension-integration)
  - [5.5 Creating a Boost Child Theme (Optional)](#55-creating-a-boost-child-theme-optional)
- [6. Usage Examples](#6-usage-examples)
- [7. Development](#7-development)
  - [7.1 Purpose and Flexibility](#71-purpose-and-flexibility)
  - [7.2 Companion Plugin](#72-companion-plugin)
  - [7.3 License](#73-license)
  - [7.4 Contributing](#74-contributing)
- [8. Directory Structure](#8-directory-structure)
- [9. Testing](#9-testing)
  - [9.1 Running PHPUnit Tests](#91-running-phpunit-tests)
  - [9.2 Example Test](#92-example-test)
- [10. Troubleshooting](#10-troubleshooting)
- [11. Compatibility](#11-compatibility)
- [12. Useful Links](#12-useful-links)
- [13. Support](#13-support)

---

## 1. Overview

This plugin customizes the visibility of **course categories** and **courses** based on:

- The user's **domain** (extracted from the `eppn` attribute, i.e. the part after `@`)
- A **custom field** (`colours`) defined at the course level

This plugin works together with a companion plugin (`shibboleth_username_fix`) that extracts the user domain from the Shibboleth `eppn` attribute and stores it in `$SESSION->user_domain`.

This allows institutions in the COLOURS alliance to control which courses are visible to different groups of users.

---

## 2. How the Plugin Works

<img alt="schema" src="https://github.com/user-attachments/assets/cada59c3-6827-4e38-bcea-a48956451864" />

### 2.1 Main Steps

#### Step 1: User Identification

When a user logs in, the plugin:

- Reads the `user_domain` from `$SESSION` (set by the companion plugin `shibboleth_username_fix`, which extracts the domain part after `@` from the Shibboleth `eppn` attribute)
- Compares it against the configured `institution_suffix` (the host university's domain, selected by an administrator from a dropdown)

#### Step 2: Group Assignment

Based on the domain comparison:

- **Host university group**: User's domain matches the configured institution domain → **no filtering is applied** (early return)
- **External COLOURS group**: User's domain does not match → filtering is applied
- **Empty domain**: If no domain is available in the session (e.g. LMU-specific case), no filtering is applied

#### Step 3: Course Filtering

Each course is tagged with a custom field named `colours` (with fallback to `is_colours` for backward compatibility). The plugin applies these rules:

| User Group | Can See |
|------------|--------|
| **Host university** | All courses (no filtering applied) |
| **External COLOURS** | Only courses where `colours` = `Yes`, `2`, or `intvalue = 2` |

#### Step 4: Category Filtering

Categories are automatically hidden when:

- All of their courses are filtered out for that user
- This prevents users from seeing empty or irrelevant categories

#### Step 5: Integration with Moodle

The filtering applies to these pages:

- **Dashboard** – Category selector is filtered dynamically using JavaScript
- **Course listing** (`/course/index.php`) – Filtered categories and courses are hidden

---

## 3. Features

- ✓ Filters **categories** based on course visibility
- ✓ Selectable **institution domain** via plugin settings (dropdown with COLOURS alliance universities)
- ✓ Works with companion plugin `shibboleth_username_fix` for `eppn`-based domain extraction
- ✓ Compatible with **Boost** theme and child themes
- ✓ Includes **PHPUnit tests** for core functionality
- ✓ Minimal performance impact (uses Moodle cache and course API)

---

## 4. Installation

### 4.1 Install the Plugin

1. Copy the plugin to:

   ```
   path/to/moodle/local/filtercolourscourses
   ```

2. Run the upgrade from CLI:

   ```bash
   php admin/cli/upgrade.php
   ```

3. Purge all Moodle caches:

   ```bash
   php admin/cli/purge_caches.php
   ```

---

## 5. Configuration

### 5.1 Plugin Settings

Navigate to:  
**Site administration → Plugins → Local plugins → Filter COLOURS Courses**

<img alt="image4" src="https://github.com/user-attachments/assets/a7e6d8d6-f4b7-460d-bffc-1bff9cbeb8d1" />

**Available options:**

- **Institution suffix**: The domain of the host university selected from a dropdown list of COLOURS alliance members

**Available institutions:**

| Domain | University |
|--------|------------|
| `univ-lemans.fr` | LMU – Le Mans University |
| `uclm.es` | UCLM – University of Castilla La Mancha |
| `unife.it` | UNIFE – University of Ferrara |
| `uni-paderborn.de` | UPB – Paderborn University |
| `hkr.se` | HKR – Kristianstad University |
| `ujd.edu.pl` | JDU – Jan Dlugosz University in Czestochowa |
| `unios.hr` | UNIOS – University of Osijek |
| `uklo.edu.mk` | UKLO – University St Kliment Ohridski Bitola |
| `venta.lv` | VUAS – Ventspils University of Applied Sciences |

**Example:**

- Setting: `univ-lemans.fr`
- User eppn: `student@uni-paderborn.de` → domain: `uni-paderborn.de`
- Result: Domain does not match → user is classified as *External COLOURS* → filtering is applied

---

### 5.2 Custom Fields Setup

The plugin requires a course custom field to function:

<img alt="image3" src="https://github.com/user-attachments/assets/fd6bbafb-362e-40bc-8ee2-5504deaeb2b5" />


**Configuration:**

- **Shortname**: `colours` (the plugin also supports the legacy shortname `is_colours` as fallback)
- **Type**: Dropdown menu
- **Values recognized by the plugin**:
  - `Yes` or `2` (intvalue `2`) → Course belongs to COLOURS
  - Any other value → Course is institution-specific (not visible to external users)

**How to create:**

1. Go to **Site administration → Courses → Course custom fields**
2. Create a new custom field with the settings above

---

### 5.3 JavaScript Integration

#### 5.3.1 What the JavaScript Does

The JavaScript handles dynamic filtering in two locations:

**Dashboard category selector:**

<img alt="image1" src="https://github.com/user-attachments/assets/ba6cbbef-096b-4964-80cd-0e2d45b6fce1" />


- Filters the dropdown options based on allowed categories
- Reads `categoryid` from each option's value attribute

**Course listing accordion:**

<img width="1173" height="768" alt="image2" src="https://github.com/user-attachments/assets/73ded33e-51c2-4c3f-93a2-029cff3a006c" />

- Filters categories and courses when accordion sections are expanded
- Uses a MutationObserver to detect dynamically loaded content

#### 5.3.2 Installation Steps

**Step 1:** Verify your theme supports custom JavaScript

Check your theme's `config.php` file (located at `theme/<themename>/config.php`):

```php
$THEME->javascripts = ['custom'];
```

**Step 2:** Copy the JavaScript file

1. Get the file from the repository: `src/js/custom.js`
2. Copy it to your theme: `path/to/moodle/theme/<themename>/javascript/custom.js`

**Step 3:** JavaScript code

If the file doesn't exist, create `custom.js` and paste this code:

```javascript
document.addEventListener("DOMContentLoaded", function () {
    // Filter on "All courses" page
    if (document.body.id === "page-course-index-category") {
        const allowedCourseCat = window.allowedCourseCategories;

        function filterCourseCategories() {
            if (!allowedCourseCat || allowedCourseCat.length === 0) return;

            // Remove disallowed category boxes
            document.querySelectorAll(".category").forEach(function (box) {
                const categoryID = box.dataset.categoryid;
                if (!allowedCourseCat.includes(categoryID)) {
                    box.remove();
                }
            });

            // Remove disallowed options from category selector
            const selector = document.querySelector('.custom-select');
            if (selector) {
                [...selector.options].forEach(opt => {
                    const url = new URL(opt.value, window.location.origin);
                    const catid = url.searchParams.get("categoryid");

                    if (catid && !allowedCourseCat.includes(catid)) {
                        opt.remove();
                    }
                });
            }
        }

        // Watch for DOM changes (accordion expansions)
        const observer = new MutationObserver(() => filterCourseCategories());
        observer.observe(document.body, { childList: true, subtree: true });

        // Initial execution
        filterCourseCategories();
    }

    // Filter on Dashboard
    if (document.body.id === "page-site-index") {
        const allowedCourses = window.allowedCourses;

        function filterCourses() {
            if (!allowedCourses) return;

            document.querySelectorAll(".coursebox").forEach(function (box) {
                const courseID = box.dataset.courseid;
                if (!allowedCourses.includes(courseID)) {
                    box.remove();
                }
            });
        }

        // Watch for DOM changes
        const observer = new MutationObserver(() => filterCourses());
        observer.observe(document.body, { childList: true, subtree: true });

        // Initial execution
        filterCourses();
    }
});
```

---

### 5.4 Renderer Extension Integration

#### 5.4.1 Why Use a Renderer?

The renderer serves three purposes:

1. **Injects JavaScript** without modifying Moodle core
2. **Separates concerns** between backend logic and frontend filtering
3. **Provides filtered data** to JavaScript only when needed

#### 5.4.2 Can This Be Improved?

Yes! This approach was chosen for practicality, but filtering could also be done entirely in PHP at the renderer or theme level. Contributions and suggestions are welcome.

#### 5.4.3 Implementation Steps

**Step 1:** Create the renderer file

In your Boost child theme, create:  
`themes/<themename>/classes/output/core_renderer.php`

**Step 2:** Extend Moodle's core renderer

```php
<?php
namespace theme_mychild\output;

class core_renderer extends \core_renderer {
    public function standard_head_html() {
        global $USER;

        // Get filtered categories from cache
        $cache = \cache::make('local_filtercolourscourses', 'filtered_course_categories');
        $data = $cache->get($USER->id);

        $categoryids = ($data && $data['filtered']) ? $data['categoryids'] : [];

        // Inject allowed categories into JavaScript
        $this->page->requires->js_init_code(
            'window.allowedCourseCategories = ' . json_encode($categoryids) . ';'
        );

        return parent::standard_head_html();
    }
}
```

**Step 3:** Clear caches

```bash
php admin/cli/purge_caches.php
```

Now the JavaScript will automatically receive the filtered category data.

---

### 5.5 Creating a Boost Child Theme (Optional)

**When do you need this?**

If you're currently using the default Boost theme and don't have a custom theme, you'll need to create a Boost child theme to implement this plugin's frontend integration.

**Why not modify Boost directly?**

Modifying Moodle's core themes (like Boost) is not recommended because:

- **Updates will overwrite your changes** when Moodle is upgraded
- **Breaks best practices** for Moodle development
- **Difficult to maintain** and troubleshoot
- **Not scalable** for future customizations

**The solution: Create a child theme**

A child theme extends Boost while keeping your customizations separate and safe. This approach:

- ✓ Preserves your changes during Moodle updates
- ✓ Follows Moodle development best practices
- ✓ Keeps your code organized and maintainable
- ✓ Allows for future scalability

**Note:** If you already have a custom theme or Boost child theme, skip this section and use your existing theme instead.


#### Step 1: Create the Theme Structure

Create these files in `/theme/mychild/`:

```
theme/mychild/
├── version.php
├── config.php
├── lang/en/theme_mychild.php
├── classes/output/core_renderer.php
└── javascript/custom.js
```

#### Step 2: Configure the Theme

**config.php:**

```php
<?php
defined('MOODLE_INTERNAL') || die();

$THEME->name = 'mychild';
$THEME->parents = ['boost'];
$THEME->javascripts = ['custom'];
$THEME->sheets = [];
```

**version.php:**

```php
<?php
defined('MOODLE_INTERNAL') || die();

$plugin->component = 'theme_mychild';
$plugin->version = 2025010100;
$plugin->requires = 2024042200; // Moodle 4.5
$plugin->maturity = MATURITY_STABLE;
```

#### Step 3: Add the Renderer

Copy the renderer code from section 5.4.3 into:  
`classes/output/core_renderer.php`

#### Step 4: Add the JavaScript

Copy the custom.js code from section 5.3.2 into:  
`javascript/custom.js`

#### Step 5: Activate and Test

1. Install the theme via CLI:

   ```bash
   php admin/cli/upgrade.php
   ```

2. Activate it: **Site administration → Appearance → Themes → Theme selector**

3. Test as a user with an external institution:
   - Dashboard category selector should hide filtered categories
   - Course listing should hide filtered courses/categories

---

## 6. Usage Examples

### Example 1: External COLOURS User

**User eppn:** `student@uni-paderborn.de`  
**Session domain:** `uni-paderborn.de`

**Plugin setting:**

- Institution suffix: `univ-lemans.fr`

**Result:**

- Domain `uni-paderborn.de` ≠ `univ-lemans.fr` → user is External COLOURS
- User sees only categories containing courses with `colours` = `Yes` / `2`
- All other categories are hidden

### Example 2: Host University User

**User eppn:** `professor@univ-lemans.fr`  
**Session domain:** `univ-lemans.fr`

**Plugin setting:**

- Institution suffix: `univ-lemans.fr`

**Result:**

- Domain `univ-lemans.fr` = `univ-lemans.fr` → user is Host University
- No filtering is applied — user sees all categories and courses

### Example 3: User Without Domain (LMU-specific case)

**Session domain:** *(empty)*

**Result:**

- No domain available → observer returns early
- No filtering is applied — user sees all categories and courses

---

## 7. Development

### 7.1 Purpose and Flexibility

While originally designed for the COLOURS alliance universities, this plugin can be adapted for:

- Multi-institutional Moodle sites with Shibboleth authentication
- Course visibility based on user domain from `eppn`
- Custom organizational structures

### 7.2 Companion Plugin

This plugin depends on `shibboleth_username_fix` to populate `$SESSION->user_domain` with the domain portion of the user's `eppn` attribute. Without this companion plugin, the observer will not apply any filtering.

### 7.3 License

This plugin is open source under **GNU GPL version 3**.  
Modifications and contributions are welcome!

### 7.4 Contributing

See `CONTRIBUTING.md` in the repository for contribution guidelines.

---

## 8. Directory Structure

```
local/filtercolourscourses/
├── classes/              # PHP classes (includes observer)
├── db/                   # Database definitions (cache, events)
├── lang/
│   ├── en/              # English language strings
│   ├── fr/              # French language strings
│   └── es/              # Spanish language strings
├── tests/               # PHPUnit tests
├── lib.php              # Core functions (filtering logic)
├── settings.php         # Admin settings interface
└── version.php          # Plugin metadata
```

---

## 9. Testing

### 9.1 Running PHPUnit Tests

From the plugin directory:

```bash
cd path/to/moodle
vendor/bin/phpunit --testsuite local_filtercolourscourses_testsuite
```

### 9.2 Example Test

From `tests/filter_test.php`:

```php
public function test_filtered_courses_for_external_user() {
    // Simulate an external COLOURS user
    $userdomain = 'uni-paderborn.de';
    $localinstitutiondomain = 'univ-lemans.fr';
    
    // Create a test course with 'colours' custom field
    $course = $this->getDataGenerator()->create_course();
    
    // Get filtered courses (domains differ → filtering applied)
    $filtered = get_filtered_courses_by_customfield($userdomain, $localinstitutiondomain);
    
    // Assert course is in filtered list
    $this->assertContains($course->id, $filtered);
}
```

---

## 10. Troubleshooting

### Common Issues

**Categories still showing for external users:**

- Verify the `colours` (or `is_colours`) custom field exists and has correct values (`Yes`, `2`, or `intvalue = 2`)
- Check that `institution_suffix` setting is correctly selected in the plugin dropdown
- Verify the companion plugin `shibboleth_username_fix` is installed and `$SESSION->user_domain` is being set
- Clear all caches: `php admin/cli/purge_caches.php`

**JavaScript not working:**

- Confirm `custom.js` is in the correct theme folder
- Verify theme config includes: `$THEME->javascripts = ['custom'];`
- Check browser console for JavaScript errors

**Renderer not loading data:**

- Ensure renderer class namespace matches your theme name
- Verify cache is being populated by the plugin
- Check file permissions on the renderer file

---

## 11. Compatibility

- **Moodle version**: 4.5+ (tested with 4.5)
- **PHP version**: 8.2+
- **Theme**: Boost and Boost child themes
- **Database**: Works with all Moodle-supported databases

---

## 12. Useful Links

- [Installing plugins in Moodle](https://docs.moodle.org/en/Installing_plugins) – Official documentation
- [Local plugins API](https://moodledev.io/docs/4.1/apis/plugintypes/local) – MoodleDev documentation
- [Plugin upgrade practices](https://moodledev.io/docs/4.5/guides/upgrade) – Upgrade API guide
- [Submitting plugins](https://moodledev.io/general/community/plugincontribution) – Plugin contribution guide
- [Moodle Plugins Directory](https://moodle.org/plugins/) – Official plugin repository (coming soon)

---

## 13. Support

For issues, questions, or contributions:

- Open an issue in the repository
- Refer to `CONTRIBUTING.md` for contribution guidelines
- Check the troubleshooting section above
