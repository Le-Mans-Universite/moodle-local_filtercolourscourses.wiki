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
  - [5.3 PHP Course Renderer Override](#53-php-course-renderer-override)
  - [5.4 JavaScript Integration (Legacy)](#54-javascript-integration-legacy)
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
  - [9.2 Test Suite Overview](#92-test-suite-overview)
  - [9.3 Key Implementation Notes](#93-key-implementation-notes)
- [10. Troubleshooting](#10-troubleshooting)
- [11. Compatibility](#11-compatibility)
- [12. Useful Links](#12-useful-links)
- [13. Support](#13-support)

---

## 1. Overview

This plugin customizes the visibility of **course categories** and **courses** based on:

- The user's **domain** (extracted from the `eppn` attribute, i.e. the part after `@`)
- A **custom field** (`colours`) defined at the course level

This plugin works on its own: it reads the user's institution domain from the Shibboleth `eppn` attribute. The optional companion plugin (`shibboleth_username_fix`) can also provide it through `$SESSION->user_domain`.

This allows institutions in the COLOURS alliance to control which courses are visible to different groups of users.

---

## 2. How the Plugin Works

<img alt="LocalFilterCOLOURSCourses V4 Schema" src="https://github.com/user-attachments/assets/78a6ac1e-f893-41ef-bd72-52af947a1611" />

### 2.1 Main Steps

#### Step 1: User Identification

When a user logs in, the plugin:

- Resolves the user's institution domain according to the **User domain source** setting (see [5.1](#51-plugin-settings)). By default it uses `$SESSION->user_domain` when the optional companion plugin `shibboleth_username_fix` sets it, and otherwise the part after `@` of the Shibboleth identity attribute (`eppn`)
- Compares it against the configured `institution_suffix` (the local institution's domain, chosen in the universities table)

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

The filtering applies to:

- **Course listing** (`/course/index.php`) – Category tree and category dropdown are filtered **server-side** by the PHP course renderer. Non-allowed categories are never included in the HTML — no flash of unwanted content (FOUC) is possible.

---

## 3. Features

- ✓ Filters **category tree** and **category dropdown** server-side — no flash of unwanted content (FOUC)
- ✓ Editable **universities table** (add, edit, delete institutions and choose the local one) with no code changes
- ✓ Configurable **user domain source**: companion plugin, Shibboleth identity attribute or e-mail domain
- ✓ Works on its own; `shibboleth_username_fix` is optional
- ✓ Contextual help icons on every setting
- ✓ Compatible with **Boost** theme and child themes
- ✓ Uses **SESSION + APPLICATION dual-cache** for minimal DB load across concurrent users
- ✓ Includes **PHPUnit tests** for core functionality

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

4. Add the renderer override to your theme (see [5.3](#53-php-course-renderer-override)). Without it the plugin only prepares the filter data and nothing is hidden.
5. Configure the plugin (see [5.1](#51-plugin-settings)).

---

## 5. Configuration

### 5.1 Plugin Settings

Navigate to:  
**Site administration → Plugins → Local plugins → Filter COLOURS Courses**

<img alt="image4" src="https://github.com/user-attachments/assets/66f6c1b5-8c8b-46ce-a90c-6219c5f1ba3e" />


**Available options:**

<!-- Screenshot suggestion: full settings page (universities table + the two settings below). -->

| Setting | What it does |
|---|---|
| **Universities list** | Table of the institutions known to the site. Add, edit or delete rows, and select the **local institution** with the radio button. Users of the local institution see every course; everyone else only sees courses tagged COLOURS. The local row cannot be edited or deleted until another row is selected. Pending changes are listed in a banner until you click *Save changes*. |
| **User domain source** | Where the user's institution domain is read from at login (see below). |
| **Identity attribute name** | Server variable that holds the `user@domain` identity (default `eppn`). Used by the *Automatic* and *Identity attribute* sources. |

<!-- Screenshot suggestion: the universities table with the unsaved-changes banner visible. -->

**User domain source:**

| Value | Behaviour |
|---|---|
| **Automatic** (default) | `$SESSION->user_domain` when `shibboleth_username_fix` sets it; otherwise the domain of the identity attribute. |
| **Companion plugin session value only** | Only the value set by `shibboleth_username_fix`. |
| **Identity attribute** | Only the domain of the identity attribute released by the identity provider during the Shibboleth login. |
| **E-mail address domain** | The domain of the user's e-mail. Less reliable, since users can edit their e-mail. |

If no domain can be determined the user is not filtered. Changes take effect the next time a user logs in.

<!-- Screenshot suggestion: the User domain source dropdown open, with the help icon popup. -->

**Default institutions** (editable from the table):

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


<img alt="Course custom field" src="https://github.com/user-attachments/assets/45d2bdf3-e630-49aa-bfca-6fadc7d740e7" />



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

### 5.3 PHP Course Renderer Override

All filtering on `/course/index.php` is performed entirely **server-side**. Non-allowed categories are never included in the HTML response — no JavaScript is needed and FOUC is impossible.

#### 5.3.1 How It Works

The Boost child theme overrides Moodle's `core_course_renderer` with two methods:

| Method | What it does |
|--------|--------------|
| `coursecat_category()` | Returns `''` for any category not in the allowed list — the category is absent from the HTML entirely |
| `course_category()` | Replaces the standard action bar with a filtered anonymous subclass of `category_action_bar` that overrides `get_category_select()` to include only allowed categories in the dropdown |

The filter state (whether the user is external + the list of allowed category IDs) is read once per request from the SESSION cache populated at login by the observer.

#### 5.3.2 File Location

> **Critical:** Moodle's `theme_overridden_renderer_factory` resolves `get_renderer('core', 'course')` to the class `theme_THEME\output\core\course_renderer`. The file **must** be at `classes/output/core/course_renderer.php` — note the extra `core/` subdirectory.

```
theme/<themename>/
└── classes/
    └── output/
        └── core/
            └── course_renderer.php   ← correct path
```

#### 5.3.3 Implementation

```php
<?php
namespace theme_mychild\output\core;

defined('MOODLE_INTERNAL') || die;

class course_renderer extends \core_course_renderer {

    private ?bool  $userfiltered      = null;
    private ?array $allowedcategorymap = null;

    private function load_filter_data(): void {
        if ($this->userfiltered !== null) {
            return; // already loaded for this request
        }
        global $CFG, $USER;
        require_once($CFG->dirroot . '/local/filtercolourscourses/lib.php');

        $cache = \cache::make('local_filtercolourscourses', 'filtered_course_categories');
        $data  = $cache->get($USER->id);

        if (!$data || empty($data['filtered'])) {
            $this->userfiltered = false;
            return;
        }
        $this->userfiltered       = true;
        $categoryids              = !empty($data['categoryids'])
            ? $data['categoryids']
            : local_filtercolourscourses_get_colours_categoryids();
        $this->allowedcategorymap = array_flip(array_map('strval', $categoryids));
    }

    private function is_category_allowed(int $categoryid): bool {
        $this->load_filter_data();
        if (!$this->userfiltered) {
            return true;
        }
        return isset($this->allowedcategorymap[(string) $categoryid]);
    }

    /** Filter the category tree — non-allowed nodes are absent from the HTML. */
    protected function coursecat_category(\coursecat_helper $chelper, $coursecat, $depth) {
        if (!$this->is_category_allowed($coursecat->id)) {
            return '';
        }
        return parent::coursecat_category($chelper, $coursecat, $depth);
    }

    /** Filter the category dropdown via a filtered anonymous subclass of category_action_bar. */
    public function course_category($category) {
        global $CFG;
        // resolve $coursecat from $category …
        $this->load_filter_data();

        if ($this->userfiltered && !empty($this->allowedcategorymap)) {
            $allowedmap = $this->allowedcategorymap;
            $actionbar  = new class($this->page, $coursecat, $allowedmap)
                extends \core_course\output\category_action_bar {

                private array $allowedmap;

                public function __construct(\moodle_page $page, object $cat, array $map) {
                    $this->allowedmap = $map;
                    parent::__construct($page, $cat);
                }

                protected function get_category_select(\renderer_base $output): ?object {
                    if ($this->searchvalue || \core_course_category::is_simple_site()) {
                        return null;
                    }
                    $all      = \core_course_category::make_categories_list();
                    $filtered = array_filter(
                        $all,
                        fn($id) => isset($this->allowedmap[(string) $id]),
                        ARRAY_FILTER_USE_KEY
                    );
                    if (empty($filtered)) {
                        return null;
                    }
                    $options = [];
                    foreach ($filtered as $id => $name) {
                        $url = new \moodle_url($this->page->url, ['categoryid' => $id]);
                        $options[$url->out()] = $name;
                    }
                    $current = new \moodle_url($this->page->url, ['categoryid' => $this->category->id]);
                    $select  = new \url_select($options, $current, null);
                    $select->set_label(get_string('categories'), ['class' => 'sr-only']);
                    $select->class .= ' text-truncate w-100';
                    return $select->export_for_template($output);
                }
            };
        } else {
            $actionbar = new \core_course\output\category_action_bar($this->page, $coursecat);
        }
        // render template and return output …
    }
}
```

**Step 4:** Clear caches after creating the file

```bash
php admin/cli/purge_caches.php
```

---

### 5.4 JavaScript Integration (Legacy)

> **Note:** JavaScript-based filtering of `/course/index.php` is **no longer needed**. Both the category tree and the category dropdown are now filtered server-side by the PHP renderer (see [section 5.3](#53-php-course-renderer-override)).

The original approach injected `window.allowedCourseCategories` into the page `<head>` via a `core_renderer::standard_head_html()` override, then used JavaScript to remove DOM elements client-side. This caused a brief flash of unwanted content (FOUC) before the JS ran and relied on client-side timing. It has been superseded by the server-side renderer.

If your use case requires client-side filtering for other pages or custom widgets, you can still inject data from the SESSION cache using a `core_renderer::standard_head_html()` override and filter DOM elements in JavaScript.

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
└── classes/output/core/course_renderer.php
```

#### Step 2: Configure the Theme

**config.php:**

```php
<?php
defined('MOODLE_INTERNAL') || die();

$THEME->name = 'mychild';
$THEME->parents = ['boost'];
$THEME->sheets = [];
```

**version.php:**

```php
<?php
defined('MOODLE_INTERNAL') || die();

$plugin->component = 'theme_mychild';
$plugin->version = 2025010100;
$plugin->requires = 2024100700; // Moodle 4.5.
$plugin->maturity = MATURITY_STABLE;
```

#### Step 3: Add the Renderer

Copy the renderer code from section [5.3.3](#533-implementation) into:  
`classes/output/core/course_renderer.php`

#### Step 4: Activate and Test

1. Install the theme via CLI:

   ```bash
   php admin/cli/upgrade.php
   ```

2. Activate it: **Site administration → Appearance → Themes → Theme selector**

3. Test as a user with an external institution:
   - Course listing (`/course/index.php`) should show only COLOURS categories — both in the tree and in the dropdown
   - Log out and back in to repopulate the SESSION cache if categories still appear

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

`shibboleth_username_fix` is optional and only needed when your site must rewrite Shibboleth usernames (for example to mark users from other institutions). The filter does not depend on it: with the default **Automatic** source it reads the domain from the identity attribute when the companion plugin is absent, so installing the filter alone is enough.

### 7.3 License

This plugin is open source under **GNU GPL version 3**.  
Modifications and contributions are welcome!

### 7.4 Contributing

Open an issue or a pull request in the project repository.

---

## 8. Directory Structure

```
local/filtercolourscourses/
├── amd/                  # AMD module of the universities table (src/ and build/)
├── classes/              # PHP classes (observer, admin setting, privacy provider)
├── db/                   # Cache and event definitions
├── lang/                 # Language packs: en, es, fr, de, it, sv, pl, hr, mk, lv
├── pix/                  # Plugin icon
├── templates/admin/      # Mustache templates of the universities table
├── tests/                # PHPUnit tests
├── CHANGES.md            # Changelog
├── lib.php               # Core functions (domain resolution, filtering logic)
├── settings.php          # Admin settings page
└── version.php           # Plugin metadata
```

---

## 9. Testing

### 9.1 Running PHPUnit Tests

Initialise the PHPUnit environment once (only needed after installation or a Moodle upgrade):

```bash
cd path/to/moodle
php admin/tool/phpunit/cli/init.php
```

Run only this plugin's suite:

```bash
vendor/bin/phpunit --testsuite local_filtercolourscourses_testsuite
```

Or filter by class name:

```bash
vendor/bin/phpunit --filter filter_test
```

### 9.2 Test Suite Overview

The test class `filter_test` (in `tests/filter_test.php`) contains **29 tests** organised in eight groups:

| Group | Tests | What is covered |
|---|---|---|
| `local_filtercolourscourses_get_filtered_courses_by_customfield` | 5 | Tagged course visible, untagged excluded, return types are `int`, missing field returns `[]`, multiple courses |
| `local_filtercolourscourses_get_category_path` | 3 | Root category, parent included, 3-level ancestor chain |
| `local_filtercolourscourses_get_colours_categoryids` | 5 | Empty result, direct category, ancestors included, APPLICATION cache hit, missing field |
| `local_filtercolourscourses_invalidate_shared_cache` | 2 | DB re-query after invalidation, cache entry removed |
| `local_filtercolourscourses_get_filtered_categories_by_customfield` | 4 | `filtered` flag true/false, return structure, `categoryids` contents |
| Observer `usr_logged` | 3 | External user → SESSION cache written; local user → skipped; empty domain → skipped |
| `local_filtercolourscourses_resolve_user_domain` and observer | 5 | Domain from the identity attribute, attribute ignored without an IdP session, session value preferred, e-mail source, external user filtered from the attribute |
| Observer `usr_logged_out` / `course_updated` | 2 | Logout clears SESSION cache; course update invalidates APPLICATION cache |

### 9.3 Key Implementation Notes

**Custom field data**

The plugin's SQL matches courses where `intvalue = 2` OR `value = '2'` OR `value = 'Yes'`. Tests insert the field data accordingly:

```php
$DB->insert_record('customfield_data', (object) [
    'fieldid'      => $this->coloursFieldId,
    'instanceid'   => $courseId,
    'intvalue'     => 2,
    'value'        => '2',
    'valueformat'  => 0,
    'timecreated'  => time(),
    'timemodified' => time(),
]);
```

**Shared helpers**

Each test class instance uses two private helpers:

- `set_up_colours_field()` — creates a single `colours` custom field (shortname `colours`, type `checkbox`) in `setUp()` so every test shares the same field without duplicate shortname conflicts.
- `tag_course_as_colours(int $courseId)` — inserts the correct `customfield_data` row for a given course.

**Cache isolation**

`setUp()` calls `local_filtercolourscourses_invalidate_shared_cache()` before every test to guarantee a clean APPLICATION cache state. `resetAfterTest(true)` handles database teardown.

---

## 10. Troubleshooting

### Common Issues

**Categories still showing for external users:**

- Verify the `colours` (or `is_colours`) custom field exists and has correct values (`Yes`, `2`, or `intvalue = 2`)
- Check that the local institution is selected in the universities table
- Check **User domain source**: with `auto` either the companion plugin sets `$SESSION->user_domain` or the identity attribute (`eppn`) must reach PHP during the Shibboleth login
- Clear all caches: `php admin/cli/purge_caches.php`

**Renderer not filtering categories:**

- Ensure the file is at `theme/<themename>/classes/output/core/course_renderer.php` (note the `core/` subdirectory)
- Verify the namespace is `theme_THEMENAME\output\core` and the class is `course_renderer extends \core_course_renderer`
- The user must **log out and back in** after plugin installation — the observer writes the SESSION cache data at login
- Clear all caches: `php admin/cli/purge_caches.php`

---

## 11. Compatibility

- **Moodle version**: 4.5 LTS to 5.3 (`$plugin->supported = [405, 503]`)
- **PHP version**: the versions supported by your Moodle release (8.1+)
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
- Check the troubleshooting section above
