# Changelog

## [0.15.0] - 2026-12-22
- `[shop_list]` accepts `items="5"` to show only the first 5 items, and `format="comma"` to show them as one comma-separated line instead of a paragraph each.

## [0.14.1] - 2026-11-21
- The Social Media Posts panel now has a pair post for every two items in the list. It stopped at four pairs, so with a List Size above 8 the items after the eighth had no pair post.

## [0.14.0] - 2026-11-16
- The weekly regeneration of the randomly selected items now runs at 12:00am on Monday in the site's timezone, instead of 6:00am UTC.
- The day-specific RSS feeds now update at 12:00am on their day in the site's timezone (Monday at 12:01am, after regeneration), instead of 6:00am UTC. Their fixed `pubDate` is now 00:00:00 instead of 06:00:00.
- Scheduled events move back to their set time on the next page load after a clock change shifts them by an hour. Existing sites move their 6:00am events the same way after updating.

## [0.13.0] - 2026-11-10
- Added a List Size setting for the maximum number of items in the shopping list (1 to 50, default 8), replacing the fixed limit of 8. Always Include items beyond the maximum are now left out instead of making the list longer.
- The Social Media Posts panel is collapsed by default. Click its heading to expand it.

## [0.12.0] - 2026-11-10
- Rows in Always Include, Not Needed and the randomly-selected grid can be reordered by dragging their label.
- "Save Settings" is now the main button and keeps the randomly selected items, while applying any new order or edits to the list. "Save & Regenerate List" is now a secondary button and picks new random items every time, even when nothing else changed.
- Randomly selected items now appear in grid row order instead of a shuffled order, so dragging grid rows sets their order on the front end.

## [0.11.1] - 2026-10-19
- Added `License: MIT` to the plugin header, matching the bundled licence file.
- The three list settings now sanitise their values when saved through the Settings API, as the plugin's own form already did.
- The weekly regeneration and daily RSS snapshot cron jobs only write to the PHP error log when `WP_DEBUG` is on.
- Renamed the bootstrap functions to `shopping_list_run()`, `shopping_list_activate()` and `shopping_list_deactivate()` so they can't collide with another plugin.
- RSS feeds use `gmdate()` instead of `date()`. Output is unchanged.
- Escaped the remaining admin-page and feed output flagged by Plugin Check, added direct-access guards to the class files, and normalised the frontend class's line endings.

## [0.11.0] - 2026-10-02
- Widened the randomly-selected grid's columns from 160px to 220px.
- Saving now removes blank rows from Always Include and Not Needed, and blank rows and columns from the randomly-selected grid (keeping the 3-row / 3×3 minimum).
- The Always Include section now names the `[shop_list]` shortcode that displays it, as Not Needed does for `[noshop_list]`.

## [0.10.0] - 2026-10-02
- Pasting multi-line text into Always Include, Not Needed, or the randomly-selected grid now fills one field per line down the column, skipping blank lines. New rows are inserted wherever the next field is already filled, so existing entries are never overwritten.
- Added a "Clear all" button beside "+ Add row"/"+ Add column" that empties the randomly-selected grid (with a confirmation).

## [0.9.2] - 2026-09-28
- Updates now come through the bundled Plugin Update Checker library instead of the plugin's own updater. The automatic updates toggle now works, and an update no longer deletes the plugin folder before installing the new one.
- Added a plugin icon on the Plugins and Updates screens.
- Added an `Update URI` header, so WordPress.org can't offer an unrelated plugin called "Shopping List" as an update.
- Uninstall now also removes the update checker's stored data.

## [0.9.1] - 2026-09-22
- Always Include, Not Needed, and the randomly-selected grid are no longer fixed-size — rows (and, for the grid, columns) can be added or removed freely, with a floor of 3 (3×3 for the grid) that a brand-new install now starts at, instead of the old fixed 8 / 40×4. Existing sites with more rows already stored keep them all.
- The clear (×) button on every field now also deletes: for Always Include/Not Needed it removes the row outright (falling back to just clearing at the 3-row floor); for the grid it removes the row or column when this is the only thing left in it, or when the row/column is entirely blank — otherwise it just clears the field.
- Social media post templates are now editable in place (Edit/Reset next to Copy), using an `[items]` token. The whole-week post and the daily posts each have their own template; the daily posts share one template between them.
- Added a "Settings" link to the plugin's entry on the Plugins screen.
- Fixed `uninstall.php` to also remove the 7 per-day RSS snapshot options and their scheduled cron events — previously only the 4 core options were cleaned up, leaving orphaned data and cron jobs behind after a full uninstall.
- Guarded the GitHub updater against a null-array warning when the release API call fails or hits its rate limit.
- Redesigned the settings page: card-style sections, section icons, and consistent spacing, using WordPress's built-in Dashicons — no new dependencies.

## [0.8.0] - 2026-05-01
- Added 7 day-specific RSS feeds, one per day of the week.
- Each feed takes a weekly snapshot at 6:00am (Monday at 6:01am to follow list regeneration).
- Snapshots store a fixed `pubDate` of "that day at 06:00:00" in WP timezone — suitable for time-triggered automations.
- Feeds fall back to the current list with a computed pubDate if no snapshot exists yet.
- All 7 snapshots initialised on plugin activation so feeds are immediately usable.

## [0.7.0] - 2026-04-09
- Code quality and integrity fixes across all includes.
- Removed dead `update_rss_feed()` method.
- Hardened updater; guarded constants.
