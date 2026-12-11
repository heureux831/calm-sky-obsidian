# Agent guide for Calm Sky

Calm Sky is an Obsidian theme. Its installable files are `theme.css` and `manifest.json` in the root of this repository. The manifest name, `Calm Sky`, is the theme name that Obsidian uses.

## Find the target vault

- Use the vault path supplied by the user. If the user names a vault, identify the corresponding directory from the available context. If there are several plausible vaults and the target is unclear, ask which one to use.
- A vault is an existing directory containing the user's notes. Its Obsidian configuration normally lives in `.obsidian/` at the vault root. Confirm the path before writing.
- If the user wants a preview, use a separate test vault. This repository's `example-vault/` contains fictional notes suitable for that purpose.

## Install the theme

1. Obtain this repository from the user's checkout or clone `https://github.com/heureux831/calm-sky-obsidian.git`. Respect the environment's filesystem and network permissions.
2. Create `<vault>/.obsidian/themes/Calm Sky/` if needed. Copy the repository's `theme.css` and `manifest.json` into that folder.
3. If the target already contains a different or customized Calm Sky theme, preserve the existing files before replacing them and tell the user where they were preserved.
4. Activate **Calm Sky** under **Settings → Appearance → Themes**. Select **Light** under Appearance to match the screenshots.

If editing configuration files is appropriate for the environment, update the existing `<vault>/.obsidian/appearance.json` as a JSON object and preserve its other keys. The relevant settings are `"cssTheme": "Calm Sky"` and `"theme": "moonstone"` for light mode. Create the file only when it is absent. Obsidian may keep settings in memory while open, so verify the active theme in the app and use the Appearance controls or reopen the vault if the file change is not applied.

## Match the example appearance

The screenshots were taken in Obsidian desktop on macOS. The following settings are optional and should be adjusted only when the user asks for the pictured layout or grants discretion over appearance:

- Set the text size to 16 px in **Settings → Appearance**. Obsidian may store the effective font size per device, so confirm the displayed size in the app.
- Turn off **Translucent window** so the blue frame displays as shown.
- On macOS, choose the hidden window frame and hide the ribbon for the compact layout in the screenshot. These settings are managed by Obsidian and can vary with version.

The theme draws blue folder icons without a community plugin. If an icon plugin is already active, check the folder icons for duplication and preserve intentional custom icons.

The theme also styles note content (tables, headings, blockquotes, callouts). If the vault has CSS snippets that restyle the same elements, mention possible overlap to the user; disable a snippet only with their agreement.

## Verify and report

- Confirm the installed `manifest.json` names the theme `Calm Sky`, and that both theme files exist.
- Confirm the theme is selected and the vault is in light mode. When GUI access is available, inspect a note and the file explorer for legible text, the blue frame, and folder icons.
- Report the target vault, changes to appearance settings, and whether the running app was visually verified. If the app cannot be inspected, say that the configuration was written and identify any remaining verification.
- Keep screenshots and sample vault content separate from the user's personal notes when producing public examples. Ask before publishing any user data.

The theme includes CSS from the MIT-licensed Minimal theme by Stephan Ango. Preserve the copyright and license notices when distributing it.
