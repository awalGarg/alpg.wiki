## Hot Swapping the renderer

It is possible to modify the `render` function and have the changes reflect in the player while the algorithm is running/inspected.

Just change the render function in your code, and hit the `Hot Swap Render` button in the toolbar. The next time a state is rendered, it will use the new render function only. This is implicitly applied retroactively.

You can also modify the CSS in the "*Additional CSS*" editor while the app is running (or before, or after), and the changes will be reflected in real time.
