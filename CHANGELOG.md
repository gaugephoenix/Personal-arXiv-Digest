# Changelog

## Unreleased — Holiday-aware scheduling

- Add an automatic holiday pause/resume policy to the starter and example profile, based on official arXiv notices and the reader's time zone.
- Authorize the existing recurring task to apply verified schedule exceptions without disabling it or changing its ordinary cadence; retain quiet freshness checks when exceptions or restart timing cannot be verified.
- Preserve pending coverage across the break, distinguish holiday deferrals from delayed releases, and catch up without duplicate papers after resumption. Document migration and scheduler-dependent limitations; live acceptance tests are still required.

## v2.1.0-beta.1 — Public beta

- Publish the v2.1 starter in a separate clean distribution repository with public onboarding instructions, example profile, annotated sample digest, FAQ, validation checklist and an MIT license.
- Preserve v2.1 ranking, five digest modes, near misses, companion paper checking, nine paper commands, feedback persistence, date-limited priorities and category reconciliation.
- Public-only documentation edits: clarify attachment-based onboarding, portable versus platform-specific capabilities, announcement-time-aware scheduling suggestions, and placement of the coverage section immediately before the full appendix. No personal profile or task content is included or modified.
- Known beta limitations: scheduled private GitHub access varies; exact historical delivery comparisons depend on accessible past digest IDs; full-batch publication and affiliations may be incomplete when sources are unavailable.

## Earlier development (private prototypes)

- v2.1: Added reading guide, related work, near misses, paper connections, richer command reminders, selectable digest modes, and profile controls.
- v2: Added structured personalized ranking, companion screening and operational recovery improvements alongside explicit feedback and the private GitHub profile.
- Initial workflow: Personalized arXiv picks, complete selected category appendix, manual Zotero saving and user-specific research profiles.

These earlier entries summarize features of the starter, not a published release history. The first public distribution starts with a new Git history.
