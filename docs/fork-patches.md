# Fork patches

Local changes on top of `upstream` (SAOG0721/Magpie, branch `experimental`).
Keep this list current so upstream merges can be checked against it.

## Windowed toolbar: window drag handle

The toolbar background drags the toolbar itself (docking and snapping), not the scaling window, and upstream (checked through 0.7.1) still has no way to move the windowed scaling window from the toolbar. This patch adds a dedicated move button (first button, followed by a group divider, windowed mode only). Pressing it posts `WM_NCLBUTTONDOWN`/`HTCAPTION` to the scaling window.

Touched places (all small, additive):

- `src/Magpie.Core/OverlayDrawer.cpp`: `if (windowed) { ... }` block just before the Pin button in `_DrawToolbar`. It uses the toolbar helpers `btnTopY`, `btnSize`, `recordButton`, `drawCenteredIcon` and `drawGroupDivider`; if upstream renames them, adapt the block.
- `src/Magpie.Core/OverlayHelper.h`: `SegoeIcons::Move` and its `ICON_RANGES` entry.
- `src/Magpie.Core/ImGuiFontsCacheManager.cpp`: `FONTS_CACHE_VERSION` bumped by one. After a merge, make sure it is still higher than upstream's value.
- `src/Magpie/Resources.language-en-US.resw`, `Resources.language-zh-Hans.resw`: `Overlay_Toolbar_MoveWindow`.

If upstream later fixes window dragging itself, drop this patch.

## Build script: release output location

`scripts/Build-Release.ps1`: `$releaseRoot` is `<primarySourceRoot>\release` (inside the repo) instead of upstream's `<workspaceRoot>\release` (the repo's parent folder). Re-check this line after a merge; upstream edits this script often.
