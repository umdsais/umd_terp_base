11.1.13
======
- `umd_terp_content_types`: The shipped Basic Page default display now lists the Hide sidebar field (`field_umdt_ct_hide_sidebar`) as hidden instead of an output field, so new installs no longer have a layout-only field enabled for display. This only affects new installs. Existing sites keep their stored display configuration, and no update hook is included.
- Works together with `umd_terp` 11.1.26, which removes layout-only fields from rendered node content for every content type and applies Hide sidebar on any content type that has the field. Sites that added the Hide sidebar field to other content types (for example Article) and show it in Manage display need the theme update to stop "On" or "Off" printing after the content; disabling the field in that content type's display is a stopgap.

11.1.12
======
- `element-hash-open`: Added missing `core/once` library dependency and explicitly injected `once` into `js/element-hash-open.js`. This fixes hash-linked accordion/tab items failing to open when `once()` was unavailable on the page.
- `element-hash-open`: Added defensive handling for invalid URL hash selectors to prevent JavaScript errors from malformed fragment identifiers.

11.1.11
======
- `ut_feature`: Added `responsive_image` to the module's own `dependencies` (it was only declared on the parent `umd_terp_base` module), since `ut_feature.module` themes the Feature image with `'#theme' => 'responsive_image'` and silently renders nothing if that module isn't enabled.
- `ut_feature`: Added update hook `8006` to install/enable `responsive_image` on sites already running `ut_feature` that haven't picked up the dependency.
- Verified the `umd_terp_feature` responsive image style and its `umd_terp_feature_lg/md/sm` image styles ship as default configuration in `umd_terp_base`'s own `config/install/` (installed automatically via the `umd_terp_base` dependency chain, and imported for existing sites via update hook `8010`).

11.1.10
======
- `ut_feature`: Updated the Feature paragraph to render its image with a `responsive_image` style (`umd_terp_feature`, with `umd_terp_feature_lg/md/sm` image styles) instead of a single fixed image style.

11.1.9
======
- `ut_card`: Fixed Card image style issues introduced in 11.1.8.

11.1.8
======
- `ut_card`: Added 2-column and 3-column Card image styles to fix image upscaling.

11.1.7
======
- `ut_alert`: Removed the link wrapper from the Alert title field.

11.1.6
======
- Update hook 8009 creates all UMDDL-prefixed image styles and sets backend display formatters for all relevant paragraph bundles.
- Paragraph templates and backend configuration are now fully aligned to use the new image styles.
- Legacy `optimized` image style references were removed from the updated paragraph template set in this release pass.
- Caches rebuilt and validated after changes.

11.1.5
======
- `ut_feature`: Replaced `maryland` theme option with `light` (Light Gray overlay). Update hook `8005` migrates any existing `maryland` values to `white` and updates the field's allowed values.
- `ut_images`: Replaced `umd-text-rich-advanced` class with `editor-content` in `paragraph--ut-image-with-text.html.twig` to prevent web-styles-library from overriding paragraph text color to grey (`#454545`).
- `ut_stats`: Changed `slot="stat"` wrapper from `<div>` to `<p>` in `paragraph--ut-stat.html.twig` to satisfy `umd-element-stat` slot validation (`div` is not an allowed element).
- `element-hash-open`: Fixed incorrect use of `once` as a Drupal behavior `attach()` parameter. `once()` should be called directly and not supplied via the behavior callback signature.

11.1.4
======
- Updated `paragraph--ut-accordion.html.twig`, `paragraph--ut-tabs.html.twig`, and `paragraph--ut-news.html.twig` to use Twig array include syntax with `@umd_terp` namespace fallback, enabling subtheme compatibility for helper partial templates.

11.1.3
======
- Added title field accessibility description to all node edit forms advising concise, descriptive titles for readability and screen reader compatibility.

11.1.2
======
- Added hero style, eyebrow, text, and CTA fields to basic page content type (`field_umdt_ct_page_hero_style`, `field_umdt_ct_hero_subtitle`, `field_umdt_ct_hero_text`, `field_umdt_ct_hero_cta`) with a collapsible "Hero Settings" field group in the edit form.

### Update Hooks
- `umd_terp_content_types_update_8009`: Creates `field_umdt_ct_page_hero_style` (list_string) field storage and instances of all four hero fields on `umd_terp_basic_page`; adds fields to the default form display and creates a "Hero Settings" `field_group` details group.

11.1.1
======
- Updated character limit tips in Carousel (120 → 96 characters) and Slideshow (120 → 96 characters) editor hints.

11.1.0
======

### Features
- Added `element-hash-open` Drupal JS behavior and library (`umd_terp_base/element-hash-open`): sets `data-visual-open="true"` on any UMD web component matching the page URL hash, enabling deep-link opening of accordions, tabs, and similar components.
- Accordion template (`ut_accordion`): attaches `element-hash-open` library; each accordion item now has a unique `id` attribute (`accordion-item-{id}`) for deep-linking.
- Mega Footer menus and Header Utility Menu are now created on fresh installs via `hook_install`.
- Added `umd_terp_base.libraries.yml` and `umd_terp_base.schema.yml`.

### Changes
- Card template (`ut_card`): image slot is now conditionally wrapped in an `<a>` tag only when a link field is present; falls back to a plain `<img>` slot.
- Sidebar menu template (`umd-terp-sidebar-menu--main.html.twig`): fragment/hash URLs (`#`) are now rendered as plain `<a>` tags to avoid Drupal's `link()` breaking them. Active trail hidden span fix applied (https://github.com/umdsais/umd_terp/issues/8).
- `UmdTerpBase.php`: API calls to UMD Today News and Calendar APIs are now wrapped in try/catch with error logging; returns `NULL` on failure instead of triggering a fatal.
- Removed `ut_news_and_events_columns` module (https://github.com/umdsais/umd_terp_base/issues/6).
- CommonMark renderer updated across modules to use `League\CommonMark\CommonMarkConverter`.

### Update Hooks
- `umd_terp_base_update_8002`: Creates mega footer menus (Column One/Two/Three) and Header Utility Menu; removes unused `footer` and `global` menus.
- `umd_terp_base_update_8003`: Removes deprecated theme settings keys (`umd_terp_header_light`, `umd_terp_sidebar_right`, etc.).
- `umd_terp_base_update_8004`: Resets link field widget settings for event, alert, and feature paragraph types.
- `umd_terp_base_update_8005`: Resets link field widget settings for event, homepage, alert, blockquote, button, card, and feature types.
- `umd_terp_base_update_8006`: Enables summary textarea display for the event body field.
- `umd_terp_base_update_8007`: Updates hero subtitle field description text.
- `umd_terp_base_update_8008`: Creates `utility-menu` menu if it does not exist.
- `ut_button_update_8003`: Re-adds `field_ut_button_center` boolean field to `ut_button_set` paragraph type.
- `ut_events_update_8007`: Shows summary textarea in event edit form.
- `ut_events_update_8008`: Clears event body field description.
- `ut_news_update_8005`: Shows summary textarea in article edit form.
- `ut_news_update_8006`: Clears article body field description.

11.0.5
======
- Image Cards Linking to Home Page: https://trello.com/c/S7jK4FV1/3-image-cards-linking-to-home-page. Readjust link definition placement.

11.0.4
======
- Image Cards Linking to Home Page: https://trello.com/c/S7jK4FV1/3-image-cards-linking-to-home-page

11.0.3
======
- All icomoon icon font assets, CSS, and references removed from base module templates.
- Sidebar menu chevron now uses inline SVG with .chevron--left class for direction and consistent styling.
- Updated SCSS to include .chevron utility class for consistent icon sizing and direction.

11.0.2
======
- Documentation improvements across all modules
- Added robust PHPDoc and Markdown docs
- Security and performance review completed
- Confirmed no unused files/folders

11.0.1
======
- Add a conflict for contrib drupal/external_data_source so that we can ensure it pulls correct version from umd_trerp_base

11.0.0
======
- Updated for D11 compatibility
- updated to use UMD Design Library for multiple components
- right sidebar option removed
- external data source module moved from contrib, to be a submodule of umd_terp_base. Composer dependencies on contrib version removed, cache clears should simply find module in new location when updates run.

8.1.67
======
- Add if statement around module functionality to avoid breakage in some subthemes

8.1.66
======
- https://github.com/umdsais/umd_terp_base/issues/6

8.1.65
======
- Update for D10 compatibility

8.1.64
======
- Revamp ut_events module, to go to calendar.umd.edu.
- Minor ut_news documantation fixes.

8.1.63
======
- Wrap preproccess in condional.

8.1.62
======
- Update help text for news feed.

8.1.61
======
- Update news and event columns ks widget to be d9 compatable.

8.1.60
======
- Update ut_feature module install to change field types for update 8001.

8.1.59
======
- Update depreciated d9 function (https://trello.com/c/GqPNgmEh/200-d09starter).

8.1.58
======
- Change news endpoint to use umd today craft cms endpoint, remove filter options from events widget (https://trello.com/c/ilmh0opr/199-utnews-updates).

8.1.57
======
- Adding UT News and Events Columns module. Displays Local Articles and Events in a two column layout.

8.1.56
======
- Aria live added to slideshow and stat group code

8.1.55
======
- Updates to allow better composer based installs

8.1.54
======
- Updates to allow better composer based installs

8.1.53
======
- Add d9 to core version requirements

8.1.52
======
- Add poster to hero video (https://trello.com/c/PMnfv7T7/134-d8-templates-video-loop-hero)

8.1.51
======
- Adjust card titles to use H2's

8.1.50
======
- Add hero video capability to homepage (https://trello.com/c/PMnfv7T7/134-d8-templates-video-loop-hero)

8.1.49
======
- Replace deprecated function menu_local_tasks() on toolbar edit button (https://trello.com/c/6vf7Cw17/168-conversation-move-templates-to-drupal-9)

8.1.48
======
- Add field to person CT to allow authors to be prefiltered (https://trello.com/c/d45iIZQ6/166-local-news-view-search-and-filter-by-author-not-working)

8.1.47
======
- Add new article search view (https://trello.com/c/JRMTMjLY/171-president-site-view-issues)
- Add field to person CT to allow authors to be prefiltered (https://trello.com/c/d45iIZQ6/166-local-news-view-search-and-filter-by-author-not-working)

8.1.46
======
- Add 3 column modifier to news feed.

8.1.45
======
- Add column choice to cards (https://trello.com/c/aNTHRt7n/158-template-card-widget-display-options)

8.1.42, 8.1.43, 8.1.44
======
- Update events CT (https://trello.com/c/J9RLFCO4/147-create-local-events-content-type-and-views)

8.1.41
======
- Remove fields from carousel (https://trello.com/c/SCDQ0IhM/150-template-carousels-accessibility)

8.1.40
======
- Remove fields from carousel (https://trello.com/c/SCDQ0IhM/150-template-carousels-accessibility)

8.1.39
======
- Make news/events take multiple filters (https://trello.com/c/zHoOFqH8/162-d8-template-news-and-event-feeds-multiple-taxonomy-term-select)

8.1.38
======
- Add spacing above ut_news "View all articles" link to avoid overlap of card

8.1.37
======
- Local events content type (https://trello.com/c/J9RLFCO4/147-create-local-events-content-type-and-views)

8.1.36
======
- Adjust events sort logic (https://trello.com/c/9hyyguAO/146-qc-logic-of-events-feed)

8.1.35
======
- Add tab index to carousel

8.1.34
======
- Removing .container element in people widget template to remove excess whitespace on sides

8.1.33
======
- Add image field to stats (https://trello.com/c/4kwGh2si/136-d8-templates-icons-in-stat-blocks)

8.1.32
======
- Remove required from select fields (https://trello.com/c/0Z1IRyYw/108-configuration-task)

8.1.31
======
- Configuration updates.

8.1.30
======
- Update help text for carousel widget to recommend 4 or more images.

8.1.29
======
- Set version number.

8.1.28
======
- Add ability to hide dark mode options.

8.1.27
======
- Adjust for new styles option in static alert.

8.1.26
======
- Fixes https://github.com/umdsais/umd_terp/issues/8, hidden span in active menu for sidebar.

8.1.25
======
- Updating alerts markup to use standard Bootstrap implementation

8.1.24
======
- Add version to .info

8.1.23
======
- Adjust button/link cenetered styles

8.1.22
======
- Global spacing adjustments (https://trello.com/c/zIpw2RwL/50-global-spacing-adjustments)

8.1.21
======
- Add ability to center links (https://trello.com/c/0QACoNud/67-create-a-class-to-make-buttons-centered-or-even)

8.1.20
======
- Correct bug in ut_text template

8.1.19
======
- Correct accordion behavior

8.1.18
======
- Adjust event slugs
- Adjust templates to be able to use quickedit

8.1.17
======
- Target correct webform field

8.1.16
======
- Adding UT Alerts module, account for more fields in feature module

8.1.15
======
- Adjust paragraphs templates to add ID, so that could be anchor linked to potentially

8.1.14
======
- Adjust taxonomy display to use theme provided variables

8.1.13
======
- Adjust priorities and initiatives machine name
- Add count for events feed module

8.1.12
======
- Removing carousel navs from card group components after removing carousel functionality on mobile in umd_terp theme

8.1.11
======
- Blockquote updates

8.1.10
======
- Update news and events cache time to 15 minutes

8.1.9
=====
- Escape fields in article query

8.1.8
=====
- Add sort by authorship date to news feed

8.1.7
=====
- umd_terp_base to class based for testing

8.1.6
=====
- Accordion and tabs dependencies
- Minor doc edits
- Move configuration into umd_terp_base module

8.1.5
=====
- Adding dependencies to umd_terp_base.info.yml

8.1.4
=====
- Add paragraphs configurations
- Add content type configurations

8.1.3
=====
- Adds aria label to text with image (fixes minor aria issue for site improve)

8.1.2
=====
- Toolbar cache fix

8.1.1
=====
- Toolbar additions

8.1.0
=====
- Initial DEV Release
