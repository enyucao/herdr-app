# Machine order: reorder machine groups in the Spaces sidebar

## What it does

With more than one machine, the Spaces sidebar groups spaces under a header per
machine. Herdr sorts those groups by machine name (local machine first). This
layout lets you choose the order: right-click a remote machine's header for
**Move up**, **Move down**, **Move to top** and **Reset order (by name)**.
"This computer" stays first. The order is kept across restarts.

## Files

- `layouts/main-machine-order.json`: a copy of Herdr's `main` layout (0.1.21)
  with title "Herdr (machine order)". Only change: its four sidebar blocks use
  the mod `sheet-side-machine-order` instead of `sheet-side`.
- `mods/sheet-side-machine-order/`: a copy of Herdr's shipped `sheet-side` mod
  (0.1.21, via `mod.clone`). Changes are marked `[machine-order]`:
  - `spaces.js`: `orderMachines(names)` sorts remote machine names by the list
    in shared state `machine.order`; names not in it follow by name.
    `moveMachine(names, name, to)` moves one (by ±1 or to the top) and saves the
    list with `setShared`. `grouped()` uses `orderMachines` instead of
    `.sort()`, and a remote machine header opens the menu on right-click.
  - `menus.js`: a `machine` menu (`machineItems()`) with the four actions above.

## Build it from scratch

1. `herdr-app do mod.clone '{"name":"sheet-side","as":"sheet-side-machine-order"}'`
   and `herdr-app do layout.clone '{"name":"main","as":"main-machine-order"}'`;
   point the layout's `"mod": "sheet-side"` blocks to the clone.
2. In the clone's `spaces.js`, replace the sorted list of remote machine names in
   `grouped()` with an order read from `shared("machine.order")`, and add a
   right-click handler on remote machine headers that opens the mod's popup
   with `props: { menu: "machine", machine, names }`.
3. In `menus.js`, render that popup's items and save the new order with
   `setShared("machine.order", [...])`; "Reset" saves `null`.

## Limits

- Only the sidebar's display order changes. Herdr's model still sorts spaces by
  machine name, so Cmd+1..9 and `space.next` keep the name order.
- Cloned files are not updated by Herdr. After a Herdr update, rebuild from
  the new `sheet-side` with the steps above if the sidebar changed.
- No network access, no programs started, no files read outside the mod,
  beyond what Herdr's shipped `sheet-side` already does (git status of spaces).

Tested on herdr-app 0.1.21, macOS (Apple Silicon). Upstream request: herdrdev/herdr-app#573.
