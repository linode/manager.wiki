# Development FAQ

## Javascript/ES6

### Promisifying a function

If a function takes a callback but you'd rather just use the `await` keyword, you can "promisify" it like so:

```js
const r = new Promise(resolve => {
    ...
    const callback = resolve;
    doThingWithCallback(arg1, arg2, callback);
});

await r;
```

Specifically, here is how you could "promisify" setTimeout:

```js
const r = new Promise(resolve => setTimeout(resolve, 1500));
await r;
```

The effect of this is that the function simply blocks here for 1500 seconds until resolve is called.

The resolve function is not accessible outside the scope of the Promise callback by default. However, you are able to hack around that by assigning it to a variable declared outside the scope of the Promise callback:

```js
let _resolve;
const r = new Promise(resolve => {
    ...
    _resolve = resolve;
    ...
})

setTimeout(_resolve, 1500);

await r;
```

This should have the effect of blocking at the `await r` line until the timeout is done and calls _resolve. Whether or not this is a good idea is debatable.

## React

### JSX and constructors

Here are some equivalencies:

```js
class RenderIt extends React.Component { ... }

new RenderIt({ prop1: '1', prop2: [] });
<RenderIt prop1="1" prop2={[]} />;
```

```js
function RenderIt(props) { ... }

RenderIt({ prop1: '1', prop2: [] });
<RenderIt prop1="1" prop2={[]} />;
```

## Enzyme

### Cannot find HTML element on Enzyme object

```js
const page = shallow(<Page />);
page.find(<div>My content</div>);
```

This will never [work](https://github.com/airbnb/enzyme/blob/master/docs/api/ReactWrapper/find.md). The only JSX objects that can be found by `find()` are `React.Component`s.

To recap the above link, here are valid arguments to `find()`:

* `page.find('.div [type="number"]')`
* `page.find(<MyComponent />)`
* `page.find('MyComponent')`
* `page.find({ href: '/my/url' })`

### Use mount when testing input onChange

Not completely sure why this is necessary.

## Misc

### Running tests runs out of memory

See #188. TLDR: try `node --max_old_space_size=8000 ./node_modules/.bin/karma start karma.conf.js` to increase the amount of memory node is allocated.

### Always await async functions

It is important to always await sync functions (such as `mount` and `*.instance().componentDidMount`). Otherwise you may end up with race conditions. Things may even appear to work correctly for a while.