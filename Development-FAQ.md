# Development FAQ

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