# Development FAQ

## Running tests runs out of memory

See #188. TLDR: try `node --max_old_space_size=8000 ./node_modules/.bin/karma start karma.conf.js` to increase the amount of memory node is allocated.

## Cannot find HTML element on Enzyme object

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

## Always await async functions

It is important to always await sync functions (such as `mount` and `*.instance().componentDidMount`). Otherwise you may end up with race conditions. Things may even appear to work correctly for a while.

## Use mount when testing input onChange

Not completely sure why this is necessary.

# How to get started.

### Inspect element of thing you want to change.

In this project the inspect element tool is useful, but sometimes won't provide enough information to `git grep` through the codebase successfully and find the exact match you are looking for.  You can also click the source link at the bottom of the page to go to the source code on github and try finding in that page, but this won't work if it's a component.  

The successful way of finding the element in the code you want is: first installing the React dev tools browser extension in Chrome, then traversing the DOM up till you find something identifiable and unique in the inspector,   and finally make sure that is highlighted and then click the React section in the dev tools.  This should give you the JSX name for the component that you can `git grep` for.
* ![image](https://cloud.githubusercontent.com/assets/1616275/20851288/90961f02-b8ad-11e6-8f01-e31e2165dad7.png)
* ![image](https://cloud.githubusercontent.com/assets/1616275/20851321/d9dc5186-b8ad-11e6-83d9-535ade219d0e.png)
* ![image](https://cloud.githubusercontent.com/assets/1616275/20851346/fc1a0888-b8ad-11e6-9e85-e7840a37b67e.png)


### Find the place in the code where the element is generated.

After git grepping you'll most likely find yourself in a block of JSX code.
`git grep dnsmanager | grep Link`
```
src/dnsmanager/layouts/IndexPage.js:                  <Link to={`/dnsmanager/${z.id}`}>{z.dnszone}</Link>
src/dnsmanager/layouts/IndexPage.js:            <Link to="/dnsmanager/create" className="btn btn-primary">Add a zone</Link>
```

### How to debug failing tests
Run `npm run test:debug`


### try catch (console.error)