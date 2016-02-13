## Control how your objects are replicated

While this is mostly not required, you can optimize the storage of your states to make the app overall more responsive. This can be done by defining your own function for cloning the state on every call to `transact`, instead of the default one.

The default one, as of this writing is simply serializing the state to a JSON string and deserializing it back to get a new object. This does a deep clone, so is mostly the most reliable way to actually get a complete copy of the object.

But JSON serialization and deserialization is slow. Consider the [example](https://github.com/awalGarg/alpg/wiki/Writing-algorithms-for-the-app---%22Getting-Started%22#example) we made in the getting started part:

```javascript
function algo(s, transact) {
    s.arr.forEach(function (el, i, arr) {
        arr[i]++;
        transact();
    });
}

var initialState = {
    arr: [2, 5, 8, 9, 20, 7, 6]
};
```

We see that there is only one property, the array, which we are mutating. Simply slicing the array would be a lot more performant for this. So if we expose a clone function as this:

```javascript
function clone (o) {
	return {
		arr: o.arr.slice(),
	};
};
module.exports.clone = clone;
```
we get the same behavior, but we don't put in a lot of time in JSON parsing and deserialization. It is a simple loop. (And yes, even though JSON is native, this userland code will still be faster.)

Here is an example with linear search where a simple shallow copy of the state will do, as we are not mutating the array object: http://awal.js.org/alpg/?gist=642f54fb817b56d138ca.
