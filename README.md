# Calm Sky

A calm, clear Obsidian theme with a soft blue window frame and comfortable contrast.

为 Obsidian 打造一个简洁、清晰的写作空间。浅蓝色顶栏、轻量文件夹图标和高对比度文字，让注意力回到内容上。

![Calm Sky workspace](assets/calm-sky.png)

## Highlights

- **A clear workspace** — a soft blue frame, compact navigation and a quiet sidebar.
- **Comfortable reading** — dark text on an off-white page, a clear link color and generous line spacing.
- **Familiar blue folders** — visible in the file explorer without installing an icon plugin.
- **Everyday writing** — styled headings, lists, checkboxes, callouts, tables and code blocks.
- **Clear content blocks** — tables with a tinted header row, striped rows and rounded borders; accented H1–H3 headings; tinted blockquotes, callout title bars, math blocks and embeds.
- **No plugin required** — install the theme files and select it in Obsidian. With the optional [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin, open **Calm Sky 正文样式** to switch the accent palette (blue, teal, purple, amber, rose), use solid table headers, turn off stripes, or simplify headings.

![Reading, callouts and code](assets/reading.png)

## Install

Calm Sky is available for manual installation.

1. Download this repository using **Code → Download ZIP** and extract it.
2. In your vault, create a folder named `.obsidian/themes/Calm Sky`. The `.obsidian` folder may be hidden in your file manager.
3. Copy **theme.css** and **manifest.json** from the extracted repository into that folder.
4. In Obsidian, open **Settings → Appearance → Themes** and select **Calm Sky**.
5. Select light mode for the appearance shown above.

For a similar layout, set the text size to 16 px and turn off **Translucent window** in Appearance. On macOS, use the hidden window frame. The screenshot also has the ribbon hidden. These are Obsidian settings, so you can choose what works for you.

## Install with an AI agent

Give an agent access to your vault and send it this request. Replace the path with your vault's actual path.

```text
Install the Calm Sky Obsidian theme from
https://github.com/heureux831/calm-sky-obsidian
into my vault at <path-to-your-vault>. Follow AGENTS.md in the repository.
Select the theme and light mode, match the recommended screenshot settings,
and verify the result if you can access the Obsidian window.
```

If you prefer to keep your existing font size or window layout, add that preference to the request. The [Agent guide](AGENTS.md) explains installation, configuration, and verification.

### 让 Agent 帮你安装

将下面的路径替换为自己的 Obsidian vault 路径，然后发给 Agent。

```text
请从 https://github.com/heureux831/calm-sky-obsidian
安装 Calm Sky 主题到我的 Obsidian vault：<你的 vault 路径>。
请阅读仓库中的 AGENTS.md，启用主题和浅色模式，按推荐配置调整界面，
并在可以访问 Obsidian 窗口时验证效果。
```

如果希望保留当前字号或窗口布局，也可以在请求中说明。

## Try the example vault

The [example-vault](example-vault/) folder contains fictional sample notes used to demonstrate the theme. Open it as a separate vault, install the theme in that vault using the steps above, and open **Notes → A clearer workspace** or **Notes → Design details**.

## Compatibility

The light appearance is designed and verified on Obsidian desktop on macOS. Dark mode uses the upstream Minimal dark styles, with matching content styling for tables, headings and quotes. Other platforms and mobile layouts have not yet been tested.

## Credits

Calm Sky builds on [Minimal](https://github.com/kepano/obsidian-minimal) by [Stephan Ango](https://stephango.com/). Minimal and the Calm Sky customizations are distributed under the [MIT License](LICENSE).
