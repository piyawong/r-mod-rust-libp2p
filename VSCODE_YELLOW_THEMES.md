# VS Code Yellow Theme Recommendations

## 🌟 Top Yellow/Golden Themes

### 1. Install from Extensions
Press `Cmd+Shift+X` (Mac) or `Ctrl+Shift+X` (Windows/Linux) and search:

### Light Yellow Themes
1. **Noctis Lux** - Soft yellow/cream background
2. **Hop Light** - Warm yellow tones
3. **Brackets Light Pro** - Yellow highlights
4. **Banana Theme** - Fun yellow theme
5. **Yellow** - Pure yellow theme

### Dark with Yellow Accents
1. **Shades of Purple (Warm)** - Purple with golden highlights
2. **Cobalt2** - Blue-yellow combination
3. **Night Owl** - Dark with yellow syntax
4. **Material Theme Ocean** - With yellow accents
5. **Dracula Soft** - Dark with yellow highlights

### Golden/Amber Themes
1. **Gold Colors Theme**
2. **Amber Theme**
3. **Golden Dracula**
4. **Sunburst Theme**

## 🎨 Quick Install Commands

Open terminal in VS Code (Terminal > New Terminal) and run:

```bash
# Install popular yellow-toned themes
code --install-extension naumovs.theme-oceanicnext
code --install-extension monokai.theme-monokai-pro-vscode
code --install-extension liviuschera.noctis
```

## ⚙️ Custom Yellow Theme (Settings.json)

Press `Cmd+,` (Mac) or `Ctrl+,` (Windows/Linux), click the `{}` icon to open settings.json:

```json
{
  "workbench.colorCustomizations": {
    // Editor colors
    "editor.background": "#2b2922",
    "editor.foreground": "#f8f8f2",
    "editor.lineHighlightBackground": "#3e3d32",
    "editor.selectionBackground": "#878b3d",

    // Sidebar
    "sideBar.background": "#252520",
    "sideBar.foreground": "#cccc99",
    "sideBarTitle.foreground": "#ffeb3b",

    // Activity Bar (far left)
    "activityBar.background": "#2b2922",
    "activityBar.foreground": "#ffeb3b",
    "activityBarBadge.background": "#ffc107",

    // Status Bar (bottom)
    "statusBar.background": "#795548",
    "statusBar.foreground": "#fff9c4",

    // Title Bar
    "titleBar.activeBackground": "#3e3d32",
    "titleBar.activeForeground": "#ffeb3b",

    // Tabs
    "tab.activeBackground": "#3e3d32",
    "tab.activeForeground": "#ffeb3b",
    "tab.inactiveBackground": "#2b2922",
    "tab.inactiveForeground": "#cccc99",

    // Highlights
    "editor.selectionHighlightBackground": "#ffd54f4d",
    "editor.findMatchHighlightBackground": "#ffd54f4d",
    "editor.findMatchBackground": "#ffc107",

    // Terminal
    "terminal.background": "#2b2922",
    "terminal.foreground": "#fff9c4",
    "terminalCursor.foreground": "#ffeb3b",

    // Buttons
    "button.background": "#ffc107",
    "button.foreground": "#000000"
  },

  // Token colors for syntax highlighting
  "editor.tokenColorCustomizations": {
    "comments": "#b8af95",
    "keywords": "#ffd700",
    "strings": "#fff176",
    "functions": "#ffeb3b",
    "numbers": "#ffc107",
    "types": "#ffd54f",
    "variables": "#fff9c4"
  }
}
```

## 🌈 Warm Yellow Theme (Lighter)

For a lighter, warmer yellow theme:

```json
{
  "workbench.colorCustomizations": {
    "editor.background": "#fffef7",
    "editor.foreground": "#5c4033",
    "editor.lineHighlightBackground": "#fff9e6",
    "editor.selectionBackground": "#ffe082",
    "sideBar.background": "#fff8e1",
    "sideBar.foreground": "#6d4c41",
    "activityBar.background": "#ffecb3",
    "activityBar.foreground": "#e65100",
    "statusBar.background": "#ffc107",
    "statusBar.foreground": "#000000"
  }
}
```

## 💡 Tips
1. After applying, restart VS Code for best results
2. Adjust `"window.zoomLevel": 1` for better readability
3. Use `"editor.fontFamily": "Fira Code"` for better code visibility
4. Enable `"editor.fontLigatures": true` for programming ligatures