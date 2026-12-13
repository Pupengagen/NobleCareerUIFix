# Noble Career UI Fix

**The Sims 4: Royalty & Legacy — career card missing after gaining a noble title through marriage**

[Download Noble Career UI Fix v1.0.0-rc.1 (.package)](https://github.com/Pupengagen/NobleCareerUIFix/releases/download/v1.0.0-rc.1/NobleCareerUIFix_1.0.0-rc.1.package) · [GitHub release](https://github.com/Pupengagen/NobleCareerUIFix/releases/tag/v1.0.0-rc.1) · [Download on CurseForge](https://www.curseforge.com/sims4/mods/noble-career-ui-fix)

![Noble Career UI Fix cover](assets/cover.png)

[Русская версия](README.ru.md) · [Changelog](CHANGELOG.md)

**Version:** 1.0.0-rc.1 (release candidate)  
**Game:** The Sims 4 — Royalty & Legacy  
**Mod type:** UI override (`.package`)

## Overview

Noble Career UI Fix restores the Career panel when a Sim with a regular career receives a noble title through marriage to a Sim pursuing a noble career.

In the unmodified game, the regular career card may appear to the right of the inherited title card, outside the visible panel. Career information becomes inaccessible even though the Sim still has their job.

The mod places the cards in a single vertical column so both the title and the regular career can be displayed. It does not intentionally change career progression, noble titles, dynasty membership, marriage or save data.

## Features

- Displays the noble title and regular career together in the Career panel.
- Restores access to career information, including work hours, pay, performance and promotion requirements.
- Retains scrolling, expandable cards and panel resizing.
- Requires no script mod or MC Command Center (MCCC).
- Changes the UI rather than removing the title or career as a workaround.

## Requirements and compatibility

- The Sims 4 with the Royalty & Legacy expansion pack for the affected noble-title scenario.
- Custom content and mods enabled in the game settings.
- A game version compatible with the overridden UI resource.

The fix was tested on December 10, 2026, on The Sims 4 for Windows (`1.130.60.1030`) with MC Command Center (MCCC) `2026.6.0` installed.

Other UI mods that override `siminfocareerpanel` may conflict. A game update may also invalidate the override, even if the original bug still exists.

The Doctor career from Get to Work was used in the original reproduction; Get to Work is not an intended dependency of the UI fix itself. Compatibility across all expansion and mod combinations has not been verified.

## Installation

1. Close The Sims 4 and back up your saves if you are testing a new mod or game update.
2. Download the Noble Career UI Fix `.package` using the link at the top of this page. If you downloaded a ZIP archive, extract it first.
3. Place the `.package` in your Mods folder, for example:

   ```text
   Documents/Electronic Arts/The Sims 4/Mods/NobleCareerUIFix/
   ```

4. Remove any older version of this mod. With the game closed, delete `localthumbcache.package` from the The Sims 4 user folder.
5. Enable **Game Options → Other → Enable Custom Content and Mods**, then restart the game if required. Script Mods Allowed is not required for this mod.
6. Load your game and open the affected Sim's Career panel.

Do not replace or edit the game's original `UI.package`.

## Uninstallation

Close the game, remove the mod's `.package` from the Mods folder, delete `localthumbcache.package` and restart the game. Removal was tested without observed adverse effects on the test save. If the underlying game bug remains, the original broken layout may return.

## Testing

The initial fix was verified in game with a level 9 Doctor (Surgeon) who received a noble title through marriage. Both the title and the regular career were visible, including the existing promotion-task progress (2/5).

All nine follow-up checks passed on the developer's test configuration:

| Test | Result |
| --- | --- |
| Expand and collapse career cards | PASS |
| Vertical scrolling | PASS |
| Resize the Career panel | PASS |
| Switch between spouses | PASS |
| Switch to Sims without noble titles | PASS |
| Other career types tested | PASS |
| Save and reload | PASS |
| Compatibility with MCCC `2026.6.0` | PASS |
| Remove the mod without observed save damage | PASS |

These results apply to the Windows test configuration listed above. The additional career types tested were not documented.

## Technical details

The fix modifies the `Initialize()` method of `SimInfoCareerPanelMain` in the Scaleform GFx resource `siminfocareerpanel`.

| Resource field | Value |
| --- | --- |
| Resource name | `siminfocareerpanel` |
| Resource type | Scale Form GFX |
| Group | `00000000` |
| Instance | `8869CD575C5993E6` |
| Language | ActionScript 3 |

Instead of allowing the default automatic layout to determine the number of cards per row, the patch supplies an explicit single-column grid as the fifth argument of `InitializeScrollList()`:

```actionscript
_loc1_.InitializeScrollList(
    this.mData,
    CareerCellView,
    SimInfoCareerPanelTunables.CAREER_CELL_MARGIN,
    SimInfoCareerPanelTunables.CAREER_SCROLLVIEW_MARGIN,
    new GridLayout(false, true, 1)
);
```

This change resolved the observed layout issue in testing. It does not modify the global `GridLayout` implementation. The mod nevertheless overrides the full GFx resource, not just this individual method at runtime.

Tools used: Sims 4 Studio and JPEXS Free Flash Decompiler (FFDec).

## Troubleshooting and bug reports

If the panel remains broken, remove older copies of the fix, clear the cache and check whether another UI mod overrides the same resource. Test on a backup save with only this fix enabled; avoid saving when other gameplay or custom-content mods are temporarily removed.

When reporting a problem, include the game build, mod version, installed UI mods (including MCCC version if applicable), the affected career and noble-title source, reproduction steps and a screenshot. Mention whether the issue persists with other mods disabled.

## Related EA bug reports

- [Noble title UI bug: regular career renders to the right instead of below](https://forums.ea.com/idea/the-sims-4-bug-reports-en/noble-title-ui-bug-regular-career-renders-to-the-right-instead-of-below/13303819)
- [Noble's Family Career Info doesn't show up in panel](https://forums.ea.com/idea/the-sims-4-bug-reports-en/rl-nobles-family-career-info-doesnt-show-up-in-panel/13187404)

## Disclaimer

This is an unofficial community-made modification. It is not affiliated with or endorsed by Electronic Arts or Maxis. The Sims and original game assets belong to their respective rights holders. No license for EA-owned assets is granted by this documentation.

See [CHANGELOG.md](CHANGELOG.md) for version history.

## In-game comparison

| Before | After |
| --- | --- |
| ![Before](assets/before.webp) | ![After](assets/after.webp) |
