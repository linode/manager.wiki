# Development FAQ

## Javascript/ES6

### When to use classes or ids

For styling purposes, you should use classes following the [BEM](http://getbem.com/introduction/) / [SUIT](https://suitcss.github.io/) convention. Neither ids or classes should be used for interacting with the DOM because you should not be interacting with the DOM in React. (Exceptions can be made for integration with 3rd-party tools or 1st-party plugins [Glish, Weblish]).

Ids should be used to link inputs and labels. Ids are also acceptable for use in naming elements for tests. However, they should not follow the BEM / SUIT style so as not to create confusion between the use of classes and ids outside the context of tests where the context is mostly styling.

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

### React.Component.prototype.setState is asynchronous

But it does take a callback:

```js
this.setState({ foo: bar }, () => {
  console.log(this.state.foo); // bar
})
```

## Linter

### Value must be omitted for boolean attributes

The following are equivalent:

```
<MyThinger foo={true} />
```

```
<MyThinger foo />
```

### Preferred import order/formatting

Group imports into possible six groups in this order:

1. Node packages (e.g. path, process)
2. Third-party packages (e.g. React, lodash)
3. 1st-party external packages (e.g. components)
4. src/~ rooted files (e.g. ~/constants)
5. test/@ rooted files (e.g. @/common)
6. Local files (e.g. ./Select)

Separate each group with two newlines and order each group's elements alphabetically. Put three newlines after the final import before the code starts.

## Tests

### Cannot find HTML element on Enzyme object

```js
const page = shallow(<Page />);
page.find(<div>My content</div>);
```

This will never [work](https://github.com/airbnb/enzyme/blob/master/docs/api/ReactWrapper/find.md). The only JSX objects that can be found by `find()` are `React.Component`s.

Don't:

```js
page.find(<div>My text</div>)
page.find('div')
```

Do:

```js
page.find('.div [type="number"]')
page.find(<MyComponent />)
page.find('MyComponent')
page.find({ href: '/my/url' })
```

### Use `mount` when testing input onChange (not `shallow`)

Synthetic events only fire when the component is mounted.

### Avoid using `to.equal(true)`

This produces mostly meaningless error messages when a test fails and almost always immediately requires more debugging to figure out what exactly is false.

Don't:

```js
expect(myStub.calledOnce).to.equal(true);
```

Do:

```js
expect(myStub.callCount).to.equal(1);
```

## Git

### Testing PR changes locally

You can fetch a PR locally on Github like so:

```sh
$ git fetch origin pull/1363/head:test-changes-to-thingy
$ git checkout test-changes-to-thingy
```

Alternatively, you can use [git-cpr](https://github.com/abemassry/git-cpr):

```sh
$ git cpr https://github.com/linode/manager/pull/1363
$ git branch
test-changes-to-thingy
```

### Committing / pushing changes to a PR that is not yours

```sh
$ git branch
test-changes-to-thingy
$ git commit -m "Fix padding of thingy"
$ git push amassry test-changes-to-thingy
```

## Misc

### Running tests runs out of memory

See #188. TLDR: try `node --max_old_space_size=8000 ./node_modules/.bin/karma start karma.conf.js` to increase the amount of memory node is allocated.

### Always await async functions

It is important to always await async functions (such as `shallow(<Foo />).instance().componentDidMount()`). Otherwise you may end up with tests that may even appear to work correctly for a while but may also break at any time.

### Filesystem runs out of memory after a while of Sketch usage

See [How Sketch took over 200GB of our MacBooks](https://medium.com/@thomasdegry/how-sketch-took-over-200gb-of-our-macbooks-cb7dd10c8163).

tldr:

```sh
defaults write -app Sketch ApplePersistence -bool no
```

And if you want to clear out the system revision history (because it's taking about half your disk space...):

```sh
sudo rm -rf /.DocumentRevisions-V100
```