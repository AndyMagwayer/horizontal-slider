# Destination card carousel

## Inspect the separate detail-panel states

[main.css](main.css) defines `.more.opened` (full height and scroll), `.menu-btn.opened`, and `.popular.opened` (expanded image and description). The entry page contains the corresponding controls/panels but no script for toggling the `opened` class. These styles are not evidence of working detail controls. In DevTools, inspect each class independently before implementing coordinated interaction.
