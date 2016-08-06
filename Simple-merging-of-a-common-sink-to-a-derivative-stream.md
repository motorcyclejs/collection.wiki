As a convenience, the `merge` method can take all child components that contain the specified sink and merge those sinks into a single derivative stream.

```js
const request$ = Collection.merge('HTTP', components$);
```

Or use the equivalent instance method:

```js
const request$ = components.merge('HTTP');