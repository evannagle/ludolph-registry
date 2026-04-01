# Ludolph Registry

Community registry for [Ludolph](https://github.com/evannagle/ludolph) — vault profiles, plugins, and jetpacks.

## Structure

```
vaults/       Vault profiles (what vaults know, not what they contain)
plugins/      Plugin manifests (MCP integrations)
jetpacks/     Jetpack recipes (workflow templates)
index.json    Auto-generated aggregate (do not edit)
```

## Publishing

### Vault profiles

Run `lu publish` to generate your vault profile, then submit a PR adding your profile to `vaults/`.

### Plugins

See the [plugin development guide](https://github.com/evannagle/ludolph/blob/develop/docs/plugins/creating-plugins.md).

### Jetpacks

Add a JSON file to `jetpacks/` with: name, description, mcps (required plugins), schedule, and setup instructions.

## Website

This registry powers [ludolph.dev](https://ludolph.dev). The `index.json` file is auto-generated on each push by a GitHub Action.
