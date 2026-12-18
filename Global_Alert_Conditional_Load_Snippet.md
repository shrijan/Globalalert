# Rapid Start — Global alert: load only when an alert is active

Shareable snippet for site sub-themes using `dphi_components` (Rapid Start). Use this when you want the global alert **JavaScript and API call** only on pages where a published alert has **Display** turned on—not on every page load.

**Reference implementation:** Energy & Climate `ec_custom_theme`  
**Does not apply to:** GSP-style `global_alert` module (different API and JS).

---

## What this does

| Without snippet (default `dphi_base_theme`) | With snippet (sub-theme) |
|---------------------------------------------|---------------------------|
| Header always includes `#global-alert-container` and attaches `component.global_alert` | Container + library only when at least one `global_alert` node is published with `field_display_flag = 1` |
| `entry.js` still guards with `once('#global-alert-container')`, but library may load anyway | No container → no library → no `GET /global-alert-display` |

Editors still manage alerts in the CMS (**Content → Global alert**). Optional ops helper: `php-script/create_global_alert.php` (Drush).

---

## Requirements

- `dphi_components` with route **`/global-alert-display`** and theme library **`dphi_base_theme/component.global_alert`**
- Content type **`global_alert`** with **`field_display_flag`** (Rapid Start standard)
- Sub-theme overrides **`block--system-branding-block.html.twig`** (or equivalent header that normally includes the alert partial)

---

## Step 1 — Twig (header branding block)

Override the branding block template in **your site sub-theme** (not `dphi_base_theme`).

**File:** `docroot/themes/custom/YOUR_SUBTHEME/templates/blocks/header/block--system-branding-block.html.twig`

Replace the unconditional include:

```twig
{% include '@dphi_base_theme/blocks/header/block--global-alert.html.twig' %}
```

With:

```twig
{% if global_alert_display %}
  {% include '@dphi_base_theme/blocks/header/block--global-alert.html.twig' %}
{% endif %}
```

Keep the rest of the file (skip links, masthead, `nsw-header`, etc.) as in the base theme.

The included partial (from `dphi_base_theme`) is:

```twig
{{ attach_library('dphi_base_theme/component.global_alert') }}

<div id="global-alert-container" role="complementary" aria-label="Alerts"></div>
```

---

## Step 2 — PHP (set `global_alert_display`)

In your sub-theme’s `.theme` file, add or extend **`hook_preprocess_block()`** for the system branding block.

**File:** `docroot/themes/custom/YOUR_SUBTHEME/YOUR_SUBTHEME.theme`

```php
/**
 * Implements hook_preprocess_block().
 */
function YOUR_SUBTHEME_preprocess_block(array &$variables): void {
  if (($variables['elements']['#plugin_id'] ?? '') !== 'system_branding_block') {
    return;
  }

  // Attach global alert only while a published alert has Display on.
  $alert_ids = \Drupal::entityQuery('node')
    ->accessCheck(FALSE)
    ->condition('type', 'global_alert')
    ->condition('status', 1)
    ->condition('field_display_flag', 1)
    ->range(0, 1)
    ->execute();

  $variables['global_alert_display'] = !empty($alert_ids);
  $variables['#cache']['tags'][] = 'node_list:global_alert';
}
```

Replace `YOUR_SUBTHEME` with the machine name of your theme (e.g. `ec_custom_theme_preprocess_block`).

**Cache:** When an editor publishes, unpublishes, or toggles Display on a global alert, Drupal invalidates `node_list:global_alert`, so the header block re-renders and the include appears or disappears without a manual cache clear in normal operation.

---

## How it fits with `entry.js`

`dphi_base_theme` loads alerts via Vite `entry.js`:

- Uses Drupal **`once('global-alert', '#global-alert-container')`** so the fetch runs only when the container exists.
- Calls **`fetch('/global-alert-display')`** and renders NSW Design System markup for each active alert.

The Twig `if` avoids emitting the container and attaching the library when there is nothing to show; that is the main performance win on pages with no active alert.

---

## Verification checklist

1. **No active alert** (`field_display_flag` off or no published `global_alert`):
   - View source: no `#global-alert-container`
   - Network tab: no request to `/global-alert-display`
2. **Active alert** (published + Display on):
   - Banner appears above header
   - One request to `/global-alert-display`
3. Toggle Display off in CMS → banner disappears after cache/tag refresh (reload page; `drush cr` only if needed in dev).

---

## VESR (no `dphi_components`) — full file list

VESR does **not** use `dphi_components` or `dphi_base_theme`. It uses the custom module **`global_alert`** (enabled in `core.extension.yml`). The conditional-load pattern is the same idea; filenames and libraries differ.

**Copy-paste examples** are in `php-script/vesr-global-alert-snippet/` (see `README.md` there).

**Reference copies** of the current VESR module + theme files (before edits) are under `php-script/vesr-global-alert-snippet/reference/`.

### Files you change (VESR)

| Action | Path |
|--------|------|
| **Create** | `vesrnsw/docroot/themes/custom/vesr/templates/blocks/block--global-alert.html.twig` |
| **Edit** | `vesrnsw/docroot/themes/custom/vesr/templates/blocks/block--system-branding-block.html.twig` |
| **Edit** | `vesrnsw/docroot/themes/custom/vesr/includes/block.inc` |
| **Edit** | `vesrnsw/docroot/modules/custom/global_alert/global_alert.module` |

### Files already on VESR (no change required for snippet)

| Path | Role |
|------|------|
| `vesrnsw/docroot/modules/custom/global_alert/global_alert.info.yml` | Module definition |
| `vesrnsw/docroot/modules/custom/global_alert/global_alert.routing.yml` | Route `/global-alert-display` |
| `vesrnsw/docroot/modules/custom/global_alert/global_alert.libraries.yml` | Library `global_alert_js` |
| `vesrnsw/docroot/modules/custom/global_alert/js/global_alert.js` | jQuery fetch + render into `#global-alert-container` |
| `vesrnsw/docroot/modules/custom/global_alert/src/Controller/GlobalAlertController.php` | JSON for active alerts (`field_display_flag`) |
| `vesrnsw/docroot/modules/custom/global_alert/src/Plugin/Block/GlobalAlertBlock.php` | Legacy block with `#global-alert-container` only — **do not use** in a region if you use the theme partial |
| `vesrnsw/docroot/modules/custom/global_alert/config/install/*.yml` | Module default config (CT + fields) |
| `vesrnsw/config/default/node.type.global_alert.yml` (+ `field.field.node.global_alert.*`, storages, displays) | Synced **Global alert** content type |
| `vesrnsw/docroot/themes/custom/vesr/vesr.theme` | Auto-includes `includes/*.inc` (where `block.inc` lives) |
| `vesrnsw/docroot/themes/custom/vesr/templates/core/page.html.twig` | Renders `{{ page.header_branding }}` (branding block lives there) |
| `vesrnsw/docroot/themes/custom/nds_v3/templates/region--header-branding.html.twig` | Older pattern: empty `#global-alert-container` in region (not used by active `vesr` branding block) |
| `vesrnsw/docroot/themes/custom/vesr/css/style.css` | NSW `.nsw-global-alert` styles (compiled; sources in `src/components/global-alert/`) |

**Optional (ops):** copy `php-script/create_global_alert.php` → `vesrnsw/scripts/create_global_alert.php` (same fields as Rapid Start).

**Do not use:** GSP `global_alert.js` or `dphi_base_theme` `entry.js` on VESR unless you migrate the whole stack.

---

### 1. New Twig partial — `block--global-alert.html.twig`

**Path:** `vesrnsw/docroot/themes/custom/vesr/templates/blocks/block--global-alert.html.twig`

```twig
{{ attach_library('global_alert/global_alert_js') }}

<div id="global-alert-container" role="complementary" aria-label="Alerts"></div>
```

---

### 2. Edit branding block — conditional include

**Path:** `vesrnsw/docroot/themes/custom/vesr/templates/blocks/block--system-branding-block.html.twig`

Add **at the top** of the file (before `attach_library('vesr/custom--nav-desktop')` and `<header>`):

```twig
{% if global_alert_display %}
  {% include '@vesr/blocks/block--global-alert.html.twig' %}
{% endif %}
```

The banner appears **above** the main `nsw-header`, similar to `nds_v3`’s `#global-alert-container` placement.

---

### 3. Preprocess — `global_alert_display` flag

**Path:** `vesrnsw/docroot/themes/custom/vesr/includes/block.inc`

Inside the existing `if ($plugin_id == 'system_branding_block') {` block, add:

```php
    $alert_ids = \Drupal::entityQuery('node')
      ->accessCheck(FALSE)
      ->condition('type', 'global_alert')
      ->condition('status', 1)
      ->condition('field_display_flag', 1)
      ->range(0, 1)
      ->execute();
    $vars['global_alert_display'] = !empty($alert_ids);
    $vars['#cache']['tags'][] = 'node_list:global_alert';
```

(`vesr_preprocess_block()` already exists in this file.)

---

### 4. Stop sitewide JS — edit `global_alert.module`

**Path:** `vesrnsw/docroot/modules/custom/global_alert/global_alert.module`

**Remove** (or delete the function body of) `global_alert_page_attachments()` — today it attaches `global_alert/global_alert_js` on **every** page, which defeats conditional loading.

Before:

```php
function global_alert_page_attachments(array &$page) {
  $page['#attached']['library'][] = 'global_alert/global_alert_js';
}
```

After: remove that hook so the library is attached **only** from `block--global-alert.html.twig` when `global_alert_display` is true.

---

### 5. How VESR JS behaves

`global_alert.js` calls `GET /global-alert-display` and fills `#global-alert-container`. With the changes above, that container and library exist only when at least one published alert has **Display** on.

Unlike Rapid Start `entry.js`, VESR does not use Drupal `once()` on the container; keeping the library off the page when there is no alert is the main guard.

---

### VESR verification checklist

1. No active alert → no `#global-alert-container` in HTML, no `global_alert.js` in assets, no `/global-alert-display` request.
2. Publish alert + **Display** on → banner above header, one API request.
3. Toggle Display off → reload; banner gone (cache tag `node_list:global_alert`).
4. Run `ddev drush cr` in dev after deploying theme/module changes.

---

## Related files in DPIE mono-repo

| Path | Purpose |
|------|---------|
| `energy-and-climate/.../block--system-branding-block.html.twig` | Rapid Start conditional include (DPHI) |
| `energy-and-climate/.../ec_custom_theme.theme` | Rapid Start preprocess |
| `rapid-start-latest/.../block--global-alert.html.twig` | DPHI container + Vite library |
| `vesrnsw/docroot/modules/custom/global_alert/` | VESR module (full stack) |
| `php-script/vesr-global-alert-snippet/` | VESR copy-paste Twig/PHP snippets |
| `php-script/create_global_alert.php` | Optional Drush helper |

---

## Document info

- **Title:** Global alert conditional load snippet (Rapid Start + VESR)
- **Version:** 2026-12-18 (VESR section added)
- **Audience:** Developers / vendors (e.g. Laro) implementing global alerts