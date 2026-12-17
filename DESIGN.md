# dotat-yanked-watch design notes

These design notes explain why dotat-yanked-watch keeps its yanked watch report sorted, small and free of runtime dependencies.

Covers yanked watch for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Caret ranges treat 0.x versions differently from 1.x and above, so this case is handled explicitly.
