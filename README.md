# Nodal Circuit Bench

A single-page DC circuit simulator built with plain HTML, CSS and JavaScript. Place parts on a grid, wire them together, set their values and press **Run** to get every node voltage and branch current using modified nodal analysis (MNA).

No build step, no frameworks, no dependencies.

## Quick start

1. Save `circuit-solver.html` anywhere on your computer.
2. Open it in any modern browser.
3. The page opens with an example circuit: a 10 V source feeding a 1 kΩ and a 2 kΩ resistor in series. Press **Run**.

Expected result for the example: N1 = 10 V, N2 ≈ 6.667 V, GND = 0 V, and about 3.333 mA through every part (33.33 mW supplied and dissipated).

> The page loads one optional Google Font. If it is offline, a system font is used instead and everything still works.

## Components

| Tool | Label | Notes |
|------|-------|-------|
| Voltage source | V1, V2… | Ideal DC source. The first tap is the **+** terminal. |
| Current source | I1, I2… | Ideal DC source. Current enters at the first tap and leaves at the second. |
| Resistor | R1, R2… | Value in ohms. `k` and `M` suffixes work (`4.7k`, `1M`). |
| Switch | S1, S2… | Tap to turn ON or OFF. ON conducts, OFF is an open circuit. |
| Wire | – | Ideal connection, zero resistance. |
| Ground | – | 0 V reference. Tap a point to place or remove one. |

Parts are numbered per type, starting at 1. When every part is deleted, numbering starts again at 1.

## How to use

1. **Pick a tool** in the toolbar. It stays active until you pick another one.
2. **Place a part** by tapping its first grid point, then its second. Ground needs one tap.
3. **Edit a part** with **Select**: tap a part, then change its value, rotate it, flip it (switch) or delete it.
4. **Run** to solve the circuit and show the results.
5. **Undo** steps back through your changes. **Delete** removes the selected part.
6. **Save circuit** stores your work in the browser. It reloads automatically next time.
7. **Clear all** empties the grid after an on-page Confirm / Cancel step.

Value suffixes: `k` = 10³, `M` = 10⁶, `m` = 10⁻³, `u` = 10⁻⁶ (for example `5m` = 5 mA, `250u` = 250 µA).

Keyboard: `Ctrl+Z` / `Cmd+Z` undoes the last change.

## Wiring and nodes

- Wires merge grid points into electrical nodes.
- A wire connects to anything attached **anywhere along its length**. A ground, a resistor end or another wire's end placed on the middle of a long wire joins that wire's node. Small dots mark these junctions.
- Two wires that only cross at a grid point, with nothing ending there, are **not** connected.
- Resistors, sources and switches connect only at their two ends.
- Everything on one continuous wire network that includes a ground is Node 0 (GND).

## Results

After **Run**, the circuit shows:

- **Voltage badges** next to each node, placed so they avoid labels and wires. A thin line links a badge to its node when it has to sit further away.
- **Current labels** on each part, with an **arrow** showing the direction of current through it.
- **Soft teal highlighting** on the paths that carry current. Parts and wires with 0 A are not highlighted.

The **Simulation results** panel below the workspace has:

- A **Solved** badge, or "Solved with N warnings" followed by the warnings.
- **Summary** cards: power supplied, power dissipated and an energy-balance check.
- **Node voltages** as cards.
- **Branch currents** as rows with the current, a size bar, the power each part dissipates or supplies, and its direction.

Once you have pressed Run, any edit (a wire, a value, rotate, delete, undo, a switch flip) recalculates the results automatically. If the edit breaks the circuit, the error message replaces them. Clear all removes the results.

### Floating nodes

A node that is not genuinely connected is never given a made-up voltage.

- A node at an unconnected terminal, or a section with no path to ground, shows **Undefined (Floating Node)**.
- A part with an unconnected terminal shows **Undefined (open circuit)** for its current, and an **Open Circuit** warning names the part and terminal (for example "R1, terminal 2").
- Intentionally open switches are not treated as problems.

## Error detection panel

The **Circuit errors & warnings** panel sits under the workspace and updates after every change. Each entry gives the location, why it happened and how to fix it. Click an entry to select and highlight the affected part on the grid.

**Errors (red) block Run:**

- Missing Ground
- Shorted Source (wire or closed switch across a voltage source)
- Conflicting or Parallel Sources
- Invalid Resistance (zero or negative)
- Open Current Source (a terminal connects to nothing)
- Simulation Error (anything else the solver cannot handle)

**Warnings (yellow) still allow Run:**

- Floating Node (a wire ending in nothing)
- Open Circuit (a loose terminal, or a section cut off from ground)
- Short Circuit (a wire or closed switch across a resistor)
- Invalid Connection (a resistor, source or switch passes over another connection point without joining it, or a ground touches nothing)
- No Power Source
- Empty Circuit

An error never freezes the page. The circuit stays editable and unchanged, so you can fix it and press Run again.

## Sign conventions

- Resistor current is positive from its first terminal to its second.
- Voltage source current is positive when it leaves the **+** terminal.
- Current source current is its set value, from the first terminal to the second.
- Switch current is positive from its first terminal to its second.
- Arrows on the grid show the direction of current through each part.

## Other behaviour

- **Rotate** turns the selected part 90° clockwise around its first terminal, which stays connected. The other end moves, so it can lose a connection at its old position. If the turn would leave the grid, nothing moves.
- **Switch:** a closed switch is solved as a 0 V link so its current is reported. An open switch is removed from the circuit and shows 0 A.
- **Save and restore:** part types, positions, rotations, values, switch states and grounds are stored in `localStorage` under the key `dc-circuit-bench-v1`.
- **Light and dark mode** follow the system setting.

## Limitations

- DC steady-state analysis only. There are no capacitors, inductors, diodes or time-based simulation.
- All components are ideal.
- The grid is 12 × 8 points.
- Saved circuits are stored per browser and per device.

## Code structure

Everything lives in one HTML file, in this order:

1. **State:** `state.parts`, `state.grounds`, the active tool, selection and results.
2. **Value helpers:** `parseVal` and `fmt` for engineering notation.
3. **Solver:** `solve()` builds the MNA matrix and `gauss()` solves it.
4. **Rendering:** `render()` redraws the SVG grid, symbols, current paths, arrows, voltage badges and junction dots, and `renderOut()` builds the results panel.
5. **Interaction:** click handlers for tools, placement, editing, rotate, switch, undo, clear and save.
6. **Wire connectivity:** `connectWires()` joins wires to everything attached along their length.
7. **Error detection:** `analyze()` produces the list of issues, and `renderIssues()` draws the panel.
8. **Persistence:** `saveCircuit()` and `loadCircuit()`.

## License

Use it, change it and share it freely.
