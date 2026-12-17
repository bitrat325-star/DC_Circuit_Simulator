# Nodal Circuit Bench

A single-page DC circuit simulator built with plain HTML, CSS and JavaScript. Place parts on a grid, wire them together, set their values and press **Solve** to get every node voltage and branch current using modified nodal analysis (MNA).

No build step, no frameworks, no dependencies.

## Quick start

1. Save `circuit-solver.html` anywhere on your computer.
2. Open it in any modern browser.
3. The page opens with an example circuit: a 10 V source feeding a 1 kΩ and a 2 kΩ resistor in series. Press **Solve**.

Expected result for the example: N1 = 10 V, N2 ≈ 6.667 V, GND = 0 V, and about 3.333 mA through every part.

> The page loads one optional Google Font. If it is offline, a system font is used instead and everything still works.

## Components

| Tool | Symbol | Notes |
|------|--------|-------|
| Voltage source | V1, V2… | Ideal DC source. The first tap is the **+** terminal. |
| Current source | I1, I2… | Ideal DC source. Current enters at the first tap and leaves at the second. |
| Resistor | R1, R2… | Value in ohms. `k` and `M` suffixes work (`4.7k`, `1M`). |
| Switch | S1, S2… | Click to turn ON or OFF. ON conducts, OFF is an open circuit. |
| Wire | – | Ideal connection, zero resistance. |
| Ground | – | 0 V reference. Tap a point to place or remove one. |

Parts are numbered per type, starting at 1. When every part is deleted, numbering starts again at 1.

## How to use

1. **Pick a tool** in the toolbar. It stays active until you pick another one.
2. **Place a part** by tapping its first grid point, then its second. Ground needs one tap.
3. **Edit a part** with **Select**: tap a part, then change its value, rotate it, flip it (switch) or delete it.
4. **Solve** to see node voltages and branch currents. Node voltages are also tagged on the grid and each part's label shows its current.
5. **Save circuit** stores your work in the browser. It reloads automatically next time.
6. **Clear all** empties the grid after an on-page Confirm / Cancel step.

Value suffixes: `k` = 10³, `M` = 10⁶, `m` = 10⁻³, `u` = 10⁻⁶ (for example `5m` = 5 mA, `250u` = 250 µA).

## Features

- **Nodal analysis solver:** wires merge grid points into nodes, then resistors, voltage sources, current sources and closed switches are stamped into an MNA matrix and solved with Gaussian elimination (partial pivoting).
- **Rotate:** each press turns the selected part 90° clockwise around its first terminal, which stays connected. The other end moves, so it can lose a connection at its old position. If the turn would leave the grid, nothing moves.
- **Switch:** a closed switch is solved as a 0 V link so its current is reported. An open switch is removed from the circuit and shows 0 A.
- **Save and restore:** part types, positions, rotations, values, switch states and grounds are stored in `localStorage` under the key `dc-circuit-bench-v1`.
- **Automatic error detection:** the circuit is re-checked after every change and before every solve. See below.
- **Light and dark mode** follow the system setting.

## Error detection panel

The **Circuit errors & warnings** panel sits under the workspace. Each entry explains where the problem is, why it happened and how to fix it. Click an entry to select and highlight the affected part on the grid.

**Errors (red) block Solve:**

- Missing Ground
- Shorted Source (wire or closed switch across a voltage source)
- Conflicting or Parallel Sources
- Invalid Resistance (zero or negative)
- Open Current Source (a terminal connects to nothing)
- Simulation Error (anything else the solver cannot handle)

**Warnings (yellow) still allow Solve:**

- Floating Node (a wire ending in nothing)
- Open Circuit (a loose terminal, or a section cut off from ground)
- Short Circuit (a wire or closed switch across a resistor)
- Invalid Connection (a part passes over another connection point without joining it, or a ground touches nothing)
- No Power Source
- Empty Circuit

Intentionally open switches are not reported as problems.

## Sign conventions

- Resistor current is positive from its first terminal to its second.
- Voltage source current is positive when it leaves the **+** terminal.
- Current source current is its set value, from the first terminal to the second.
- Switch current is positive from its first terminal to its second.

## Limitations

- DC steady-state analysis only. There are no capacitors, inductors, diodes or time-based simulation.
- All components are ideal.
- Parts connect **only at their endpoints**. A wire passing over another part's terminal does not connect to it (the error panel warns about this).
- The grid is 12 × 8 points.
- Saved circuits are stored per browser and per device.

## Code structure

Everything lives in one HTML file, in this order:

1. **State:** `state.parts`, `state.grounds`, the active tool, selection and results.
2. **Value helpers:** `parseVal` and `fmt` for engineering notation.
3. **Solver:** `solve()` builds the MNA matrix and `gauss()` solves it.
4. **Rendering:** `render()` redraws the SVG grid, symbols, halos and result tags.
5. **Interaction:** click handlers for tools, placement, editing, rotate, switch, clear and save.
6. **Error detection:** `analyze()` produces the list of issues, and `renderIssues()` draws the panel.
7. **Persistence:** `saveCircuit()` and `loadCircuit()`.

## License

Use it, change it and share it freely.
