# Personal editor settings

This repo backs up my Cursor / Grok Build user settings and shortcuts so I can restore them on another Mac or reuse them in another editor.

| File | Contents |
| --- | --- |
| [vscode/settings.json](vscode/settings.json) | Editor appearance, formatting, inline suggestions, and extension preferences |
| [vscode/keybindings.json](vscode/keybindings.json) | Keyboard shortcuts, including the sidebar toggle fix |

## Restore in Cursor / Grok Build

1. Open the Command Palette with **Cmd+Shift+P**.
2. Run **Preferences: Open User Settings (JSON)** and copy in `vscode/settings.json`.
3. Run **Preferences: Open Keyboard Shortcuts (JSON)** and copy in `vscode/keybindings.json`.

Merge the entries into your existing files if you want to keep local customizations. Later keybinding rules take precedence when their conditions match, so keep the exported rules in their original order.

On my Mac, both files live in `~/Library/Application Support/Cursor/User/`. To refresh this backup, copy the two user files back into `vscode/` and review the diff before committing.

The appearance and formatter settings reference One Dark Modern Pro (`aleksa-codes.one-dark-modern-pro`), Charmed Nest Icons (`aaa-lt.charmed-nest-icons`), and Oxc (`oxc.oxc-vscode`). Install those extensions to restore that setup.

## Shortcuts

| Shortcut | Action |
| --- | --- |
| **Ctrl+R** / **Cmd+R** | Toggle File Explorer |
| **Ctrl+G** / **Cmd+G** | Toggle Source Control |
| **Ctrl+T** / **Cmd+T** | Toggle the integrated terminal |
| **Ctrl+E** / **Cmd+E** | Open Quick Open and cycle through recent files |

With Explorer or Source Control showing, pressing its shortcut again closes the sidebar even after focus moves to the editor. Pressing the other shortcut switches views.

## Grok Build Tab

Inline suggestions are enabled in the exported settings. Grok Build stores some Tab preferences separately. To match the saved setup, open **Grok Build Settings → Tab** and enable **Tab** and **Suggestions While Commenting**. Leave **Whitespace-Only Suggestions** off.

## Reuse in another editor

In VS Code, use the same two Command Palette commands and merge the settings and shortcuts you want. On macOS, VS Code stores these files in `~/Library/Application Support/Code/User/`. Cursor-specific settings, theme names, or commands may need adjustment. For editors with a different configuration format, use the shortcut table and settings file as a reference for recreating the setup.
