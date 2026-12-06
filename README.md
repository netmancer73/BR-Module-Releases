# BR Development — Module Releases

Versioned distribution for **BR Development** Foundry VTT modules.

This is a **release-only** repository. The source repository, development history, internal documentation, and game/campaign files remain private. Releases are not automatically submitted to the Foundry package directory.

## Blade Runner: Command Center

- **Current pilot version:** `0.3.5`
- **Foundry VTT:** Version 14
- **Published by:** BR Development
- **Install / update manifest:** https://raw.githubusercontent.com/netmancer73/BR-Module-Releases/main/blade-runner-command-center/module.json
- **Version-pinned ZIP:** https://github.com/netmancer73/BR-Module-Releases/releases/download/blade-runner-command-center-v0.3.5/blade-runner-command-center-v0.3.5.zip

This v0.3.5 stabilization release includes full-window UI background and titlebar control corrections, recursive folder counts, GM-only world Item creation, streamlined COMMS, and eight verified audio cues packaged in the release ZIP. Automated JavaScript, COMMS privacy, Item control, audio-integrity, and packaging checks passed. Live GM/player UI testing, existing Item Card adapter integration, and shared Skill Roll audio bindings still need acceptance. Previous releases remain available for rollback. Foundry/Forge package updates are user-initiated; publication alone does not change a running instance.

## Standard release workflow

For an approved build, BR Development will use the private source repository and its gated release workflow to validate the module, package every required runtime asset (including audio), publish a new immutable semantic-versioned ZIP, update the stable Forge manifest **only after successful publication**, and verify both the release asset and manifest. Never silently overwrite an existing release tag. Package publication does **not** automatically install or reload the live Foundry world; Forge module updates are a separate user/admin action. Keep rollback versions available.

## Distribution policy

Only approved versioned module packages and their update manifests are published. The development repository remains private. Public download availability does not, by itself, grant permission to rebrand or redistribute these modules as someone else's work. Any third-party content and licenses retain their respective terms.

The public distribution endpoint may be made private when active development finishes. Previously downloaded copies cannot be recalled.

**Attribution:** BR Development.

*Independent project; not officially affiliated with Foundry Virtual Tabletop, Free League Publishing, or Blade Runner rights holders. Respective product names and trademarks belong to their owners.*
