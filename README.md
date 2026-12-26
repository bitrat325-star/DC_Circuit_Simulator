# Circuit Simulator

A single-page DC circuit simulator built with plain HTML, CSS and JavaScript. Place parts on a grid, wire them together, set their values and get every node voltage and branch current from modified nodal analysis (MNA). It also has voltmeters and ammeters, live voltage and current indicators, a current-flow animation, saved circuits, light and dark themes, and a practice mode that checks your answers against the solver.

No build step, no frameworks, no dependencies.

## Quick start

1. Save `circuit-solver.html` anywhere on your computer.
2. Open it in any modern browser.
3. The page opens with an example circuit: a 10 V source feeding a 1 kΩ and a 2 kΩ resistor in series. The voltages and currents already appear on the grid. Press **RUN SIMULATION** for the full results.

Expected result for the example: N1 = +10 V, N2 ≈ +6.667 V, GND = 0 V, and about 3.333 mA through every part (33.33 mW supplied and dissipated).

> The page loads one optional Google Font. If it is offline, a system font is used instead and everything still works.

## The interface

A navy top bar sits above a three-panel workspace.

- **Top bar:** logo and name, **New Circuit**, **Save Circuit**, Load, Reload, **Undo**, **Redo**, the **Simulator / Check My Answer** switch, the **☀️ Light / 🌙 Dark** toggle and **Clear All**. Load, Reload, Undo and Redo show only icons on narrower windows (hover for their names).
- **Left, Components:** Select / Move, then Sources (Voltage Source, Current Source), Passive Components (Resistor), Connections (Wire, Ground, Switch) and Measuring Instruments (Voltmeter, Ammeter). The selected tool is highlighted and stays active until you pick another.
- **Centre, workspace:** a 16 × 10 grid with zoom out, zoom in and **Fit** (Ctrl + mouse wheel also zooms, 50% to 300%). Below it are the legend and the selected-part bar (value, turn ON/OFF, Rotate, Delete).
- **Right, Solver & Results:** a status chip, the **RUN SIMULATION** button, the errors and warnings panel, and the scrollable results.

On narrow screens the panels stack and the component library becomes a scrolling strip. Both side panels collapse with their arrow buttons: the library shrinks to an icon rail and the results panel shrinks to the Run button. Between about 1000 and 1100 px wide the library collapses by itself. The grid keeps a minimum working size and scrolls inside its frame.

## Components

| Tool | Label | Notes |
|------|-------|-------|
| Voltage source | V1, V2… | Ideal DC source. The first tap is the **+** terminal. |
| Current source | I1, I2… | Ideal DC source. Current enters at the first tap and leaves at the second. |
| Resistor | R1, R2… | Value in ohms. `k` and `M` suffixes work (`4.7k`, `1M`). |
| Wire | – | Ideal connection, zero resistance. |
| Ground | – | 0 V reference. Tap a point to place or remove one. |
| Switch | S1, S2… | Tap it to turn it ON or OFF. ON conducts, OFF is an open circuit. |
| Voltmeter | VM1, VM2… | Measures the voltage across two points (in parallel). The first tap is the **+** terminal. |
| Ammeter | AM1, AM2… | Measures the current of a branch (in series). Positive when current flows from the first tap to the second. |

Parts are numbered per type, starting at 1. When every part is deleted, numbering starts again at 1. Value suffixes: `k` = 10³, `M` = 10⁶, `m` = 10⁻³, `u` = 10⁻⁶ (for example `5m` = 5 mA).

## Using the simulator

1. **Pick a tool** in the component library.
2. **Place a part** by tapping its first grid point, then its second. Ground needs one tap.
3. **Edit a part** with **Select / Move**: tap a part, then change its value, turn a switch ON or OFF, rotate it or delete it.
4. **Move a part** by dragging it with Select / Move (a dashed preview shows where it will land), or select it and press the arrow keys. Wires do not follow a moved part, so its old connections come loose and the checker will warn about them.
5. **Rotate** turns the selected part 90° clockwise around its first terminal, which stays connected. The other end moves. If the turn would leave the grid, nothing moves.
6. **RUN SIMULATION** solves the circuit and fills in the results panel. Once you have run it, any edit recalculates the results automatically.
7. **Undo / Redo** step back and forward through your changes. A new edit clears the redo history.
8. **New Circuit** and **Clear All** both ask first, then empty the grid, and both can be undone. New Circuit also resets the view.

Keyboard: `Ctrl+Z` / `Cmd+Z` undo, `Ctrl+Y` or `Ctrl+Shift+Z` redo, arrow keys nudge the selected part, `Delete` removes it, `Enter` checks an answer in Check My Answer.

## Wiring and nodes

- Wires merge grid points into electrical nodes.
- A wire connects to anything attached **anywhere along its length**. A ground, a resistor end or another wire's end placed on the middle of a long wire joins that wire's node. Small dots mark these junctions.
- Two wires that only cross at a grid point, with nothing ending there, are **not** connected.
- Resistors, sources, switches and meters connect only at their two ends.
- Everything on one continuous wire network that includes a ground is Node 0 (GND).

## Indicators on the circuit

Every indicator comes straight from the nodal-analysis solver. Nothing is estimated or random, and they update on every edit, value change or switch flip, without pressing Run.

- **Rail colours:** wires and the leads of parts are coloured by the node they belong to. Nodes above ground are **red** (positive). Ground and nodes at or below it are **blue** (negative or return). A node with no defined voltage is grey. A node keeps one colour along its whole length, and a small badge marks each rail.
- **Wire labels:** this is a DC simulator, so the badges read **+** and **−**. The **Wire labels** switch under the grid can relabel the same red and blue rails as **L** and **N**. Your choice is remembered.
- **Voltage (V):** node badges show the voltage from ground with its sign (for example +6.667 V). Resistors, current sources and switches also show the voltage across them in amber beside the part, with **+** at the higher end and **−** at the lower end.
- **Current (I):** each part shows its current in teal, with an arrow beside it. Arrowheads on the wires and the moving dots follow conventional current. Teal shading highlights the paths that carry current.
- **Units:** voltages in **V**, currents in **mA** (or **A** at 1 A and above) and resistances in **kΩ**. Power keeps an automatic unit (W, mW).
- **Placement:** labels and badges are positioned to avoid each other and the parts. A thin line links a badge to its node when it has to sit further away.
- **When the circuit can't be solved:** the indicators are hidden, a note above the legend says why, and the Solver & Results panel gives the fix.

The colours and L / N labels are a visual convention for this simulator only. They do not make a circuit safe or correct for real mains wiring.

### Current-flow animation

Small dots move along the wires and through the leads of every part to show conventional current (from the + side of a source, around the circuit, back to the − side).

- The direction comes from the solver's calculated current. Wire currents are found from the part currents with KCL, so on a parallel circuit the wire before the junction carries the sum of the branch currents and the wire after it carries less.
- Speed grows with the size of the current. Dots on a branch with no current (for example behind an open switch) stop moving and are drawn faded.
- **Animate current** (above the grid) turns the dots off and on. It starts off if your system asks for reduced motion.

## Solver & Results panel

After **RUN SIMULATION** the panel shows:

- A **Solved** chip, or "Solved with N warnings" followed by the warnings.
- **Summary** cards: power supplied, power dissipated and an energy-balance check.
- **Node voltages** as cards.
- **Branch currents** as rows with the current, a size bar, the power each part dissipates or supplies, and its direction.
- **Meters** with the voltmeter and ammeter readings.

If the circuit breaks after an edit, the error message replaces the results. Clear All removes them.

### Floating nodes

A node that is not genuinely connected is never given a made-up voltage.

- A node at an unconnected terminal, or a section with no path to ground, shows **Undefined (Floating Node)**.
- A part with an unconnected terminal shows **Undefined (open circuit)** for its current, and an **Open Circuit** warning names the part and terminal (for example "R1, terminal 2").
- Intentionally open switches are not treated as problems.

## Voltmeter and ammeter

Both instruments are part of the nodal-analysis model, so the readings come from the solver and are electrically correct.

- **Voltmeter:** modelled as a very large resistance (1 GΩ), so it hardly disturbs the circuit. It reads the voltage from its **+** terminal to its **−** terminal. A reversed voltmeter shows a negative reading.
- **Ammeter:** modelled as a very small resistance (1 µΩ). It reads the current from its first terminal to its second, with an arrow showing the direction. A reversed ammeter shows a negative reading.
- Readings appear next to the meter and update live after every change. They are also listed under **Meters** in the results.
- A meter with an unconnected terminal reads **—** (undefined), and the Open Circuit warning names it.
- Invalid placements are caught: an ammeter across a voltage source or plain wire is a red **Ammeter Short Circuit** error that blocks Run. An ammeter in parallel with a resistor, or a voltmeter placed in series, gives a yellow warning.

## Errors and warnings

The **Circuit errors & warnings** panel (top of the right panel) updates after every change. Each entry gives the location, why it happened and how to fix it. Click an entry to select and highlight the affected part on the grid.

**Errors (red) block Run:**

- Missing Ground
- Shorted Source (wire or closed switch across a voltage source)
- Conflicting or Parallel Sources
- Ammeter Short Circuit
- Invalid Resistance (zero or negative)
- Open Current Source (a terminal connects to nothing)
- Simulation Error (anything else the solver cannot handle)

**Warnings (yellow) still allow Run:**

- Floating Node (a wire ending in nothing)
- Open Circuit (a loose terminal, or a section cut off from ground)
- Short Circuit (a wire or closed switch across a resistor)
- Ammeter in Parallel and Voltmeter in Series
- Invalid Connection (a resistor, source, switch or meter passes over another connection point without joining it, or a ground touches nothing)
- No Power Source
- Empty Circuit

An error never freezes the page. The circuit stays editable and unchanged, so you can fix it and run again.

## Saving and loading

- **Save Circuit** stores the current circuit under an automatic name (for example "Circuit Dec 23, 11:39 PM"). Every save is kept, up to 30.
- **Reload** restores the last saved circuit. The last saved circuit also opens automatically when you open or refresh the page.
- **Load** opens the **Saved circuits** list. Press **Load** next to a circuit to bring it back, **Delete** (then confirm) to remove it, or type a name and press **Save as** to save the current circuit under that name.
- Loading is undoable: **Undo** returns you to the circuit you had before.

A save contains the part types, numbers, grid positions, rotations, values, switch states, wires and grounds, so the exact same circuit is rebuilt. It also records the netlist (which parts connect to which nodes) and the node voltages and branch currents from the solver. After loading, the simulator solves the circuit again and tells you whether the new results match the stored ones.

Saves live in the browser's `localStorage` (`dc-circuit-bench-v1` for the last save, `dc-circuit-bench-lib-v1` for the list), so they survive closing or refreshing the page. They stay on that browser and device.

## Check My Answer mode

Switch to **Check My Answer** with the toggle in the top bar.

1. Choose a difficulty (Beginner, Intermediate or Advanced), a topic (Ohm's law, Node voltage, Branch current, Equivalent resistance, KCL, KVL, Power) and optionally a specific circuit, or press **New question** for a random one.
2. Read the question and look at the circuit diagram. Component values are random each time.
3. Type your answer, choose the **answer type** (Voltage, Current, Resistance or Power), then press **Check Answer**. Prefixes such as `3.3m` or `4.7k` are accepted, and answers within about 1% count as correct.
4. You get **Correct!** or **Incorrect!**. A wrong answer gets a hint about the concept or the next step, without the solution. Common slips (wrong answer type, unit prefix off by 1000, wrong sign, rounding) get a specific hint.
5. **Reveal Solution** shows the correct answer and the step-by-step explanation. **Retry** starts the same question again. **Open in simulator** loads the circuit into the workspace so you can run it yourself.

Every correct answer is calculated by the same nodal-analysis solver that the simulator uses, not from stored values. Equivalent resistance is the source voltage divided by the source current from the solver, and powers come from the solver's currents.

**Progress** lists your questions with their status (correct, incorrect or revealed) and the number of tries. You can retry any of them or all the incorrect ones. Progress is saved in the browser (`dc-circuit-practice-v1`).

## Light and dark mode

The **☀️ Light** and **🌙 Dark** buttons in the top bar switch the theme instantly, with no refresh.

- The whole interface changes together: panels, buttons, inputs, menus, error messages, results, the circuit grid, wires, symbols, labels and the Check My Answer mode. All colours come from CSS variables.
- Your choice is remembered in the browser and applied before the page first paints, so it stays the same when you refresh and when you switch modes.
- Until you choose, the page follows your system's light or dark setting.
- Text in both themes meets the WCAG 4.5:1 contrast guideline.

## Sign conventions

- Resistor current is positive from its first terminal to its second.
- Voltage source current is positive when it leaves the **+** terminal.
- Current source current is its set value, from the first terminal to the second.
- Switch current is positive from its first terminal to its second.
- A closed switch is solved as a 0 V link so its current is reported. An open switch is removed from the circuit and shows 0 A.

## Limitations

- DC steady-state analysis only. There are no capacitors, inductors, diodes or time-based simulation.
- All components are ideal.
- The grid is 16 × 10 points.
- Wires do not follow a part when you move it.
- Saved circuits and progress are stored per browser and per device.

## Code structure

Everything lives in one HTML file, in this order:

1. **State and helpers:** `state.parts`, `state.grounds`, the active tool, selection and results; `parseVal`, `fmt` and the V / mA / kΩ formatters.
2. **Solver:** `solve()` builds the MNA matrix and `gauss()` solves it. Meters are a large and a small resistance in the same equations.
3. **Wire connectivity:** `connectWires()` joins wires to everything attached along their length.
4. **Rendering:** `render()` redraws the SVG grid, symbols, rail colours, badges, labels, arrows and junction dots. `renderOut()` builds the results panel.
5. **Current-flow animation:** `buildFlow()` finds each wire's current with KCL, and a `requestAnimationFrame` loop moves the dots.
6. **Error detection:** `analyze()` produces the list of issues and the live solver result, and `renderIssues()` draws the panel.
7. **Interaction:** the shared toolbar handler, placement, editing, rotate, drag-to-move, undo and redo.
8. **Workspace and panels:** zoom, fit, collapsing panels and the solver status chip.
9. **Saving and loading:** `saveCurrent()`, `reloadLast()`, `restoreData()` and the saved-circuits list.
10. **Theme and Check My Answer:** the theme toggle, the question templates and `checkAnswer()`.

## License

Use it, change it and share it freely.
