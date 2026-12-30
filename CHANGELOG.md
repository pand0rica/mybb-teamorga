# Changelog

All notable changes to Teamorga are documented here.

---

## [Unreleased]

### Fixed
- **Editing suggestions jumped to other posts or thread pages:** "Edit" and "Cancel" now open the page containing the suggestion, and saving returns to the edited suggestion instead of the first one on the page. Activating/deactivating a suggestion on later thread pages now works and stays there. Upgrade: deactivate and reactivate the plugin to load the changed templates.
- **Empty `teamorga-fd-wrap` spans piled up in `forumdisplay_thread`:** deactivation only removed the variable, not the surrounding span, because of an escaping error in the search pattern. Deactivation and activation now remove the whole span, including leftover empty ones. Upgrade: deactivate and reactivate the plugin once.
- **Participation buttons looked unanswered after responding:** the topic panel now shows your current status and offers only the other options ("More time" stays, to change the date). Upgrade: deactivate and reactivate the plugin to load the changed template.

---

## [1.3.0] – 2026-12-06

### Added
- **UserCP "My team tasks":** topics you own where all responses are in now appear as a task (implement/publish). Needs at least one active suggestion; the team account is ignored.
- **Archive forums:** new setting (forum select). Topics in these forums are treated like priority "Inactive" (no reminders, no open-task alerts); the stored priority stays untouched. Upgrade: deactivate and reactivate the plugin to create the setting.
- **Add a suggestion afterwards:** authors can attach a suggestion to their own, already posted replies in Teamorga threads via an "Add suggestion" button under the post. Upgrade: deactivate and reactivate the plugin to load the new templates.
- **UserCP page "My team tasks"** (`usercp.php?action=teamorga`): open topics and unvoted suggestions of the current team member, sorted by deadline (suggestions by post order). Only threads from forums where Teamorga is enabled are listed, and a topic counts as open for a participant only while their own response is still pending.
- **Private reminders** on that page (title, date, note; mark done, reopen, delete) in the new table `teamorga_reminders`.
- Upgrade: deactivate and reactivate the plugin to create the table and load the new templates.

### Fixed
- **Index alerts showed up for deleted threads.**
- **Index alerts were duplicated on every reactivation** of the plugin.
- **SQL error when giving up topic ownership** (the owner column is set to `NULL`).
- **"Edit" opened several suggestions at once:** clicking *Edit* on one suggestion switched every suggestion on the page that the user may edit into edit mode, because only the action was checked, not the `sug_id`. Now only the clicked suggestion opens its edit form.
- **Re-activation from the CLI crashed** with "Call to a member function getByCode() on bool": MyAlerts' `AlertTypeManager::getInstance()` returns `false` until one of its hooks has run, which never happens outside a page request. A new helper `teamorga_alert_type_manager()` creates the instance on demand; activation, deactivation and the alert helper use it.
- **Vote could not be withdrawn after "Request changes":** only the "In favour" state offered a *Withdraw* button. Both states now have it; withdrawing sets the vote back to pending, returns to the suggestion's own post and confirms with "Vote withdrawn". Votes and withdrawals on deactivated suggestions are refused. Upgrade: deactivate and reactivate the plugin to load the changed template.
- **MyAlerts notifications silently stopped firing** (suggestion reactions, time
  proposals) once the alert types went missing from the `alert_types` table. Root
  cause: `teamorga_deactivate()` deleted the alert-type rows without refreshing
  MyAlerts' alert-type cache, so a later reactivation read the stale cache,
  assumed the types still existed and skipped re-adding them. `teamorga_deactivate()`
  now refreshes the cache after deletion, and alerts are fired through a new
  self-healing helper (`teamorga_get_alert_type()`) that verifies against the
  table and recreates a missing type on the fly.
- **`{$post['teamorga']}` undefined in PMs, previews and announcements.** Every postbit flavour now gets an empty default.
- **Alert types missing in the UCP alert settings** while the plugin is switched off: the labels (`myalerts_setting_teamorga_*`, English and German) are loaded via `myalerts_load_lang`.
- **Priority label text colour** in the forum display was overridden by the dim label colour.
- The `▶` pseudo-element content is written as a CSS escape.

### Changed
- **Settings follow the forum language.** New admin language files (English, German)
  provide `setting_group_teamorga` / `setting_teamorga_*`; they are loaded on the ACP
  settings page. The texts stored at install time are English now (fallback).

### Removed
- `bug.PNG` (debug screenshot) from the repository root.

### Changed
- **Front end fully translatable.** All 33 templates and every `redirect()`/`error()` message
  now use language strings (English and German); the language file is loaded once per
  request in every hook that renders output (`teamorga_load_lang()`). Previously the forum
  UI was hard-coded German and the English language file only covered alerts.
- **Action buttons follow the MyBB theme** (dev kit `debugging.md` #22): every action is an
  `<input type="submit" class="button">` – navigation (add to Teamorga, edit topic, edit
  suggestion, cancel) via GET forms, state changes via POST forms. The plugin no longer
  styles its own buttons (`.teamorga-btn*` rules removed); the “More time” toggle is a
  plain JavaScript button. Participation and time-proposal buttons post
  `teamorga_status_<status>` / `proposal_accept|proposal_decline`; the old field names are
  still accepted.
- Inline styles of the suggestion field moved into the stylesheet.
- German label “Owner” → “Verantwortlich”, gender-neutral messages.

**Update note:** deactivate and reactivate the plugin so the new templates and stylesheet are
installed.
- New installations default *Groups* and *Editor Groups* to Super Moderators, Administrators and Moderators (3, 4, 6). **Upgrade note:** if you left *Forums* or *Groups* empty to mean “all”, set them to *All* in the settings after updating.

### Fixed
- **Direct `$mybb->input[...]` access.** All 15 reads of `tid`, `ttid`, `fid`, `sug_id`,
  `kick_uid` and `proposal_uid` now use `$mybb->get_input(..., MyBB::INPUT_INT)`.
- **`global $lang` declared mid-function** in `teamorga_forumdisplay()`; moved to the
  top. The language file is now loaded there, so the priority label no longer falls back
  to the raw key.
- **Hard-coded German deadline labels** in the forum list (“überfällig”, “Heute!”,
  “in X Tagen”) moved to the language files (`teamorga_fd_*`, en + de).
- Integer columns in the stylesheet queries of `teamorga_activate()` are no longer quoted.
- Empty *Forums*, *Groups* and *Editor Groups* settings meant “all” in the code although the setting descriptions say “-1 for all”. On a fresh install (all three empty) every member therefore saw the Teamorga fields in every forum, could edit every suggestion, and every user became a participant of new topics. Now MyBB's meaning applies: `-1` (*All*) = all, empty (*None*) = none – no forum, no group (only the team account), nobody may edit other people's suggestions, only the organizer is added as participant.

### Changed
- German label “Teilnehmer” → “Teilnehmende”.
- Added `.claudeignore`. README: install step, optional MyAlerts integration and the
  “Änderung erwünscht” vote are now documented correctly.

## [1.2.0] – 2026-04-11

### Added
- Forumdisplay: colored priority badge, equivalent to the showthread panel
- Forumdisplay: status dot repositioned to the left of the priority stripe
- Forumdisplay / showthread: localized priority label (uses language file)

### Fixed
- Inactive topics are no longer marked as "overdue" in forumdisplay
- Declining a "need more time" proposal now correctly removes the user from all active suggestions
- Inactive suggestions no longer trigger CTA banners; pending participant rows are cleaned up on deactivation and re-created on reactivation
- Suggestions whose linked post no longer exists are auto-deactivated on the next showthread load
- Suggestion edit form now stretches to full width inside the suggestion box
- Status dot in forumdisplay no longer renders on its own line (changed to `inline-block`)

### Security
- `kick_participant` and `update_ownership` now validate that the submitted `ttid` belongs to the current thread (prevents cross-thread manipulation)
- Integer values in SQL queries are no longer wrapped in single quotes (consistent with MyBB conventions)
- `memo_cutoff` date value is now passed through `$db->escape_string()` before use in SQL

---

## [1.1.0] – 2025

### Fixed
- Missing `owner` column in database schema
- `deadline` column now stored as VARCHAR (was DATE, broke empty values)
- `teamorga_is_installed()` used wrong field name
- CSS stylesheet insert bug in `teamorga_activate()`
- Hardcoded table prefix in `teamorga_index()`
- `teamorga_newreply()` always-truthy check

### Added
- `verify_post_check()` CSRF protection on all POST handlers
- Postbit and newreply template injections
- Participant setup when adding an existing thread retroactively

### Changed
- Helper functions renamed with `teamorga_` prefix
- Templates moved to `inc/plugins/teamorga/templates/` subdirectory
- TemplateLoader updated to upsert existing templates

---

## [1.0.0]

- Initial release
