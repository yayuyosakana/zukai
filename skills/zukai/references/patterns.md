# Choose the figure by the question

| Reader question | Figure | Suggested helper |
|---|---|---|
| What happens in what order? | Labeled boxes and directed arrows | `box`, `row`, `connect` |
| How do the parts fit together? | Component diagram with groups | `box`, `group`, `frame`, `connect` |
| Where does a path branch or merge? | Shared trunk that splits or joins | `fan`, `fan_in` |
| How does a loop unfold step by step? | The same diagram revealed one step at a time | `tag=`, `save_steps` |
| Which cells belong to which role? | Grid of labeled cells | `cells` |
| Where does each item sit along a quantity? | Axis with ticks and marks placed by value | `ruler` |
| Which gates act on which qubits? | Circuit with one wire per qubit | `circuit` |
| How do observations vary by condition? | Individual points and a summary interval | `dot_strip` |
| How large are the effects across outcomes? | Estimates and intervals around a reference | `forest` |
| How does a measure change over time? | Lines with optional time annotations | `line_chart`, `events` |
| Where do two measurements agree? | Scatter plot with a diagonal | `scatter(..., diag=True)` |
| How many cases fall in each category? | Bars from zero with a labeled axis | `bar_chart` |
| How does composition change? | Stacked bars with a common ordering | `stacked_bar` |
| Where are the largest values in a matrix? | Heatmap with numbers in the cells | `heatmap` |
| How does a quantity split across stages? | Sankey diagram with a common width scale | `sankey` |

## Keep the evidence visible

- For `dot_strip`, pass one value list per condition as `groups`, the interval endpoints as `ci`, and the sample unit as `unit`. Use `err_kind="ci95"`, `"sd"`, or `"sem"` to match the analysis.
- Use a shared axis across panels when comparing magnitudes. If each panel needs its own scale, tell the reader in the caption.
- For heatmaps, use a shared scale when colors need to be comparable across columns. If columns represent different units, label the scale accordingly and retain the numeric labels.
- For Sankey diagrams, use consistent units throughout and check that incoming and outgoing amounts balance at intermediate nodes.
- For charts based on an equation, compute the plotted values from the equation. Preserve the script alongside any inputs needed to reproduce the figure.

## Let the parts carry the layout

- Keep the `Node` each helper returns and pass it to `connect`, `fan`, `fan_in`, and `frame`. When a box moves, the arrows and frames move with it.
- `connect` draws a straight arrow when two boxes are nearly aligned and an elbow otherwise. Choose the sides with `connect(a, b, "bottom", "left")` when the default route crosses another part.
- For a loop, tag each step and call `save_steps`. It writes the full figure and one file per earlier step, each showing the parts up to that step and fading the rest.
- In `cells`, pass `kinds` as a function of row, column, and value so the coloring follows a rule the caption can state.
- `ruler` returns a scale. Place each mark with `scale(value)` so positions come from the data. Pass `log=True` for a logarithmic axis.
- `circuit` takes the wire labels and a list of operations such as `("RY", 0, "x_{0}")`, `("CNOT", 0, 1)`, and `("M", 0)`.
