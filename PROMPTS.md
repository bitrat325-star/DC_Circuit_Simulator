PROPMT 1:
"Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid
where I can place a DC voltage source, resistors, a ground and wires, connect
them, and set their values. Add a Run button that solves the circuit with
nodal analysis and prints every node voltage and branch current. Start with
the simplest version that works for one source and two resistors in series,
and explain the code structure before writing it."


Resut : Successfull

Status : AI generated the webpage,
and it was saved and tested successfully in the browser

PROMPT 2:
Modify the existing webpage circuit simulator by adding a Clear All button.

Button placement: Place the Clear All button in the top toolbar of the circuit simulator, preferably on the far right side, alongside other control buttons such as Run, Pause, Undo, or Redo. Make it clearly visible and easy to access without interfering with the existing layout.
AND if I select one item it should not return to 'select' button BUT it should stay on that specific button as long as I don't touch any other button
Functionality:

- When clicked, remove all circuit components, wires, connections, and elements from the workspace at once.
- Reset the canvas to a completely empty state.
- Display a confirmation dialog asking, "Are you sure you want to clear the entire circuit?"
- Provide Confirm and Cancel options.
- If Cancel is selected, keep the circuit unchanged.
- If Confirm is selected, clear the entire circuit.

Design: Use a clean, modern button design with a trash/delete icon and a distinct red color to indicate its destructive action.

Ensure the feature works smoothly without affecting any existing simulator functionality, tools, or settings.

WORKING AND RESULT:
Web browser simulator works perfectly for the given functions 
i tested it with two parallel 1k ohm resistors connecting parallel to 5V source
