<!--
NEWS.md is the running release log and the draft of each release's notes
(obot.agent/skills/rc-release-notes/SKILL.md): newest section first; unreleased
work accumulates under a vX.Y.Z (Upcoming) heading that loses the suffix when
the release is cut; the GitHub release publishes from the section verbatim.
-->

# safety-histogram v3.0.0 (Upcoming)

The P004 pilot: the safety histogram rebuilt on Chart.js, replacing the legacy Webcharts renderer while preserving the original's clinically relevant behavior. Version number provisional until the release is scoped.

- **Chart.js rewrite of the safety histogram** — the modernized renderer, with the original's control grouping mirrored, listing and annotation requirements completed, and demo assets refreshed.
- **A Playwright end-to-end harness and requirement-keyed test driver** cover browser behavior and evidence for the migration's requirement matrix.
- **Dead legacy Webcharts source and tooling removed** once the rewrite's coverage made it safe to retire.

# Earlier releases

- v2.5.0 and earlier are upstream [RhoInc/safety-histogram](https://github.com/RhoInc/safety-histogram/releases) releases predating this fork's modernization.
