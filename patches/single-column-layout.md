# Single-column layout patch

Target: `siminfocareerpanel` / Group `00000000` / Instance `8869CD575C5993E6`.

Class: `widgets.Gameplay.SimInfoHUD.CareerPanel.SimInfoCareerPanelMain`.
Method: `Initialize()`.

1. Add the import `import olympus.layout.GridLayout;`.
2. In the existing `InitializeScrollList` call, append `new GridLayout(false, true, 1)` as the fifth argument. Leave the other four arguments unchanged.
3. Recompile the modified resource in JPEXS, and import it into a separate override package in Sims 4 Studio, keeping the original resource key.

This describes the locally tested modification; it is not a standalone ActionScript source file or a compiled mod. Do not edit the installed game's original UI.package. Re-check the target against each game update.
