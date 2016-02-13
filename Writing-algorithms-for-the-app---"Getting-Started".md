## Writing algorithms for the app - "Getting Started"

You don't have to write "special" algorithms for this app. You can copy paste your usual algorithm code (in JS). With just minor edits to them, you can run them in this app and visualize how they go.

The app basically takes a CommonJS module which exports the following properties.

#### `algo` (function)
The algo function is passed two parameters, a state object (conventionally named `s`), and a magical signal function (conventionally named `transact`). You can define the value of the state object passed on first invocation as shown later in this doc.

When the algorithm is run, this `algo` function is called with those two parameters and it runs till completion in one go. You have to mutate the state object as your algorithm does work. Every time you change the state object in an interesting way which you want the UI to reflect, call the `transact` function (with no arguments). This will record the change in state and store it.

Think of this as a story board animation. You are given an empty board, and you draw on it. Then you take a picture of the board every time you add something to the board. Then you play all the pictures in a sequence and you get an animation! Except that here, you let the "playing" and "screenshotting" part to be done by the app.

Note that this function is ran in the same thread as the main thread, so if you end up in an infinite loop or something of that sorts, you will jam the app.

##### Example:
```javascript
function algo(s, transact) {
	s.arr.forEach(function (el, i, arr) {
		arr[i]++;
		transact();
	});
}
```
So this basically iterates on the `arr` property of the state object, increments every value, and calls `transact` every time it does so.

Where did the `arr` property come from? As stated above, you can define the initial value of the state object in your module. We will discuss that now.

#### `initialState` (object)

The `initialState` object (which must be an object, not a primitive) defines... well, the initial value of the state object passed to your `algo` function when it is first called. If your module does not expose this object, it defaults to a new empty object (`{}`). Most of the times you'd want to fill this in with random data of some sorts.

##### Example:
```javascript
var initialState = {
	arr: [2, 5, 8, 9, 20, 7, 6]
};
```

That's obviously over-simplified for demonstration purposes. But you get the point.

If you want to take user input for this object, you have two options:

- use the `prompt` or `confirm` DOM functions. These are sync, and while they don't make for the best UX, they are pretty ok for lightweight user input. Note that the module is not executed unless the user hits the `Run` button, so they won't hog the user's screen either.
- add form elements to the element with id `view`, and hook `change` handlers to those. When the app is run, the `view` element is emptied of all elements. Remember to lose any references to these objects as well when the dom changes. I plan on exposing APIs to make this easier, but for now, you'd have to do this manually.

#### `render` (function)

This function defines how the state will be rendered in the DOM. It is passed two parameters. First is a state object (the one you mutate in your `algo` function), and the next is constructor for easily creating a virtual dom tree. This constructor is the well known `virtual-hyperscript` constructor, documented at https://github.com/Matt-Esch/virtual-dom/tree/master/virtual-hyperscript#virtual-hyperscript as of now.

##### Example:
```javascript
function render(s, h) {
	return h('div', s.arr.map(function (el) {
		return h('span', String(el));
	}));
}
```

So it just returns a `div` containing a `span` element for each element in the array, and those `span` elements will have their value as their text contents. Simple enough!

## Exporting it

You can export the stuff you want via simple CommonJS exports.

```javascript
module.exports = {
	algo: algo,
	render: render,
	initialState: initialState,
	algoName: 'demo'
};
```

So, as you can see, we just added what we defined until now, and also added an `algoName` property which is optional, but hints the UI what to show in the "Currently Playing" label.

You can test this out by hitting `Ctrl+Enter` or hitting the `Run` button in the toolbar above. You can also add some CSS to it to make it look a bit better. Feel free to change the CSS while the app is running. It will be updated live without resetting any state. Here is a link to the above working live: http://awal.js.org/alpg/?gist=cd95208996ac97a8c6c1.

Once you have made your first algorithm, feel free to hit the `Save` button. That will change the url in the address bar, which you can then give to anyone else, and they will see what you see!

## Logging from your algorithm

The `logger` object is made available to the algorithm code which implements the following methods: `log`, `error`, `warning`, `info`, `debug`, and `createNew` (which returns a sub-logger, if needed). These logs are printed to the app console with timestamps and a color hint based on the log level.