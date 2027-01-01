# HOI4 Engine Accelerator
Players and mod authors need faster campaign tests that still produce the same game state.
This checkout contains the design, profiles and test plan. It has no runnable accelerator, build command or downloadable release.

## Where work stands
- Start with `README.md` and `docs/DIRECTION.md` for scope and milestones. Profile the game first and implement measured changes in original Rust. This replaces the earlier plan to adopt upstream code. Use upstream for comparison only and retain the applicable license notices.
- Follow the loader and module boundaries in `ARCHITECTURE.md`.
- Check switch choices against `docs/PROFILES.md` and behavior changes against `docs/CHANGES.md`.
- Use `CONTRIBUTING.md` for issue and pull request practice. The repository has no agent-specific helpers.

## Test a candidate when available
- Follow `docs/CORRECTNESS-CRITERIA.md` for the whole experiment.
- Pin one game build, start, DLC set, mod list and settings. Leave the player idle.
- Run off twice, then on twice, each for 365 days at speed 5. Remove the files completely for both off runs.
- Collect 12 complete monthly saves per run. Mapping a live save can block the next write.
- Compare the two baseline runs first. If they differ, equality is untestable.
- Compare each enabled run with the baseline and its repeat. Record the first divergent month separately from timing. Require matching results and repeatable gains in every pair. There is no fixed percentage target.

## Release format
- Check `docs/RELEASE-FORMAT.md` before packaging a Windows candidate.
- The versioned x64 ZIP needs its files at the root, including the manifest, hashes and license notices.
- The installer expects a non-draft GitHub release with a three-part v tag. Never include game files or third-party mods.
