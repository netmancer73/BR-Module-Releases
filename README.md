# BR Development — Module Releases

Versioned distribution for **BR Development** Foundry VTT modules.

This is a **release-only** repository. The source repository, development history, internal documentation, and game/campaign files remain private. Releases are not automatically submitted to the Foundry package directory.

## Blade Runner: Command Center

- **Current pilot version:** `0.3.6`
- **Foundry VTT:** Version 14
- **Published by:** BR Development
- **Install / update manifest:** https://raw.githubusercontent.com/netmancer73/BR-Module-Releases/main/blade-runner-command-center/module.json
- **Version-pinned ZIP:** https://github.com/netmancer73/BR-Module-Releases/releases/download/blade-runner-command-center-v0.3.5/blade-runner-command-center-v0.3.6.zip

This v0.3.6 testable stabilization release includes revised window controls/minimization, COMMS background and bottom-anchored composer, full timestamp ordering with date headers, unread-state migration, history pagination, recursive folder counts, GM-only Item creation, and eight bundled SFX cues with corrected Foundry v14 autoplay. Automated tests and gated packaging/publication checks passed. **Known integration gaps:** the current HUD/Common UI read-only Item Card provider and the four shared Skill Roll cues have not yet been wired into the installed suite, and live GM/player visual acceptance remains outstanding. Previous versions remain available for rollback. Forge/Foundry module updates are user-initiated; publishing does not change a running world.

## Standard release workflow

For an approved build, BR Development will use the private source repository and its gated release workflow to validate the module, package every required runtime asset (including audio), publish a new immutable semantic-versioned ZIP, update the stable Forge manifest **only after successful publication**, and verify both the release asset and manifest. Never silently overwrite an existing release tag. Package publication does **not** automatically install or reload the live Foundry world; Forge module updates are a separate user/admin action. Keep rollback versions available.

For Command Center, an approved release request is committed to `release-requests/command-center.json` in the private development repository with the exact reviewed source commit SHA and version. The reusable `approved-command-center-request.yml` workflow dispatches the guarded `approved-forge-publication.yml` publisher. **Routine builds require no user ZIP handling or temporary workflow creation.** User installation continues through the unchanged stable update manifest.

## Distribution policy

Only approved versioned module packages and their update manifests are published. The development repository remains private. Public download availability does not, by itself, grant permission to rebrand or redistribute these modules as someone else's work. Any third-party content and licenses retain their respective terms.

The public distribution endpoint may be made private when active development finishes. Previously downloaded copies cannot be recalled.

**Attribution:** BR Development.

*Independent project; not officially affiliated with Foundry Virtual Tabletop, Free League Publishing, or Blade Runner rights holders. Respective product names and trademarks belong to their owners.*
