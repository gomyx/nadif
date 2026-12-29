# nadif design notes

These design notes explain why nadif keeps its yanked fix report sorted, small and free of runtime dependencies.

Covers yanked fix for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.
