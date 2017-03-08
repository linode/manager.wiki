## Inspect element of thing you want to change.

In this project the inspect element tool is useful, but sometimes won't provide enough information to `git grep` through the codebase successfully and find the exact match you are looking for.  You can also click the source link at the bottom of the page to go to the source code on github and try finding in that page, but this won't work if it's a component.  

The successful way of finding the element in the code you want is: first installing the React dev tools browser extension in Chrome, then traversing the DOM up till you find something identifiable and unique in the inspector,   and finally make sure that is highlighted and then click the React section in the dev tools.  This should give you the JSX name for the component that you can `git grep` for.
* ![image](https://cloud.githubusercontent.com/assets/1616275/20851288/90961f02-b8ad-11e6-8f01-e31e2165dad7.png)
* ![image](https://cloud.githubusercontent.com/assets/1616275/20851321/d9dc5186-b8ad-11e6-83d9-535ade219d0e.png)
* ![image](https://cloud.githubusercontent.com/assets/1616275/20851346/fc1a0888-b8ad-11e6-9e85-e7840a37b67e.png)


## Find the place in the code where the element is generated.

After git grepping you'll most likely find yourself in a block of JSX code.
`git grep dnsmanager | grep Link`
```
src/dnsmanager/layouts/IndexPage.js:                  <Link to={`/dnsmanager/${z.id}`}>{z.dnszone}</Link>
src/dnsmanager/layouts/IndexPage.js:            <Link to="/dnsmanager/create" className="btn btn-primary">Add a zone</Link>
```

Inside of JSX there may be some logic, but most likely there will be variables and logic above the JSX that do some of the work to determine how the JSX will be displayed and which variables will be rendered.

## How to debug failing tests
Run `npm run test:debug`

Go to the failing test and enter a `console.log` on each line.  Every line that you can. usually the line right before and after a `;` with a line break. You'll then find out which line it's failing on.  This may be a problem with the test itself, or a problem with the code it references.  If it's a problem with the code it references, it could be a conditional that's not being met.  The only other way to get some debugging in there is to `console.log` on every line if you can't find the line it's erroring out on.  Here's some handy commands for that if you use vim.

```
%s/;\n/;\rconsole.log('REPLACETHIS!');\r/g
let n=[0] | %s/REPLACETHIS!/\=line(".") . " from rescue page"/g
```
then when you find the statement, remember the statement because the line numbers will be all off when you return the page back to normal with
```
%s/^console.log(.*\n//g
```

## Code reuse

In order to use a function in a different file you have to export it from the current one.  Let's take a truncated example like this:
```javascript
export class EditPage extends Component {
  constructor() {
    super();
  }

  getItem() {
    // do work
    dispatch...
    this.setState({ ... });
    return <div>Some JSX</div>;
    // something like that
  }

  render() {
    return (
      <div>{this.getItem()}</div>
    )
  }
}
```

and you want to reuse `getItem()` in a different file.  Let's make a component out of that function and use it wherever we would like.

The component
```javascript
import { Component } from 'react';

export function getItem() {
  // do work
  dispatch...
  this.setState({ ... });
  return <div>Some JSX</div>;
  // something like that
}
```

The original file will look like:
```javascript
import { Component } from 'react';
import { getItem } from '~/src/path/to/components/GetItem.js';

export class EditPage extends Component {
  constructor() {
    super();
    this.getItem = getItem.bind(this);
  }

  render() {
    return (
      <div>{this.getItem()}</div>
    )
  }
}
```

and in the other file:
```javascript
import { Component } from 'react';
import { getItem } from '~/src/path/to/components/GetItem.js';

export class NewPage extends Component {
  constructor() {
    super();
    this.getItem = getItem.bind(this);
  }

  render() {
    return (
     <p>{ this.getItem() }</p>
    )
  }
}
```

## Adding a new page

Here we'll be using the Nodebalancers page as an example.  To start out we have a Nodebalancers page and we want to look at an individual nodebalancer summary page.

Nodebalancers > Nodebalancer

Here is an early version of the nodebalancers page
`src/nodebalancers/index.js`
```javascript
import React from 'react';
import { Route, IndexRoute } from 'react-router';

import IndexPage from './layouts/IndexPage';
import CreatePage from './layouts/CreatePage';
import NodebalancerPage from './nodebalancer';

export default (
  <Route path="/nodebalancers">
    <IndexRoute component={IndexPage} />
    <Route path="create" component={CreatePage} />
    {NodebalancerPage}
  </Route>
);
```

then we add these two lines
```javascript
import NodebalancerPage from './nodebalancer';
```
```javascript
{NodebalancerPage}
```

We make all the new files and directories we'll need.
```
cd src
cd nodebalancers
mkdir nodebalancer
touch index.js
mkdir layouts
cd layouts
touch IndexPage.js
```

then in `src/nodebalancers/nodebalancer/index.js`
```javascript
import React from 'react';
import { Route, IndexRoute } from 'react-router';

import IndexPage from './layouts/IndexPage';

export default (
  <Route path=":nbLabel">
    <IndexRoute component={IndexPage} />
  </Route>
);
```

then we add a placeholder for the new page. IndexPage.js
`src/nodebalancers/nodebalancer/layouts/IndexPage.js`
```javascript
export default function () {
  return null;
}
```

## Getting Data from the API

In this example we'll show getting data from the API where that data happens to be a subresource.
Before you start please compare these code samples to the implemented code as the method to get data out of the API might change.

First we have to change the manager code that interacts with the API. Let's take a look at the `src/api/configs/nodebalancers.js` file.  Before it looked like this:
```javascript
import {
  genConfig, ReducerGenerator, genActions,
  ONE, MANY, PUT, DELETE, POST,
} from '~/api/apiResultActionReducerGenerator';

export const config = genConfig({
  plural: 'nodebalancers',
  singular: 'nodebalancers',
  endpoint: id => `/nodebalancers/${id}`,
  supports: [ONE, MANY, PUT, DELETE, POST],
});

export const actions = genActions(config);
export const { reducer } = new ReducerGenerator(config);
```

Afterwards we add a subresource.  This gets the data from the API and the rest of the codebase does the actual [XHR](https://xhr.spec.whatwg.org/) to the API and puts the response into the Redux state, this code tells it what you want and how to put it in.
This is what it looks like after:
```javascript
import {
  genConfig, ReducerGenerator, genActions,
  ONE, MANY, PUT, DELETE, POST,
} from '~/api/apiResultActionReducerGenerator';

export const config = genConfig({
  plural: 'nodebalancers',
  singular: 'nodebalancers',
  endpoint: id => `/nodebalancers/${id}`,
  supports: [ONE, MANY, PUT, DELETE, POST],
  subresources: {
    _configs: {
      plural: 'configs',
      singular: 'config',
      endpoint: (id, nbConfigId) => `/nodebalancers/${id}/configs/${nbConfigId}`,
      supports: [ONE, MANY, PUT, POST, DELETE],
    },
  },
});

export const actions = genActions(config);
export const { reducer } = new ReducerGenerator(config);
```

Once that is added we can come back to our file and pull that data out of the Redux state and display it.

First we add the data to the preload function inside of the IndexPage class
```javascript
export class IndexPage extends Component {
  static async preload({ dispatch, getState }, { nbLabel }) {
    try {
      const { id } = await dispatch(getObjectByLabelLazily('nodebalancers', nbLabel));
      await dispatch(nodebalancers.configs.all([id]));
    } catch (response) {
      // eslint-disable-next-line no-console
      console.error(response);
      dispatch(setError(response));
    }
  }
  constructor(props) {
```
I've truncated it for clarity.  First we get the id from the nodebalancer label.  This was passed to us from the previous page, then we want to get all of the configs for that nodebalancer.

Then we make sure the props which comes from the Redux state matches the react state which is specific to this page that we're currently on.


```javascript
constructor(props) {
  super(props);
  const updateCurrentNodebalancer = (setState) => (props) => {
    const currentNodebalancer = Object.values(props.nodebalancers.nodebalancers).filter(
      n => n.label === props.params.nbLabel)[0];
      (setState || this.setState)({ currentNodebalancer });
  };

  // currentNodebalancer needs to be updated now and every time props changes
  this.componentWillUpdate = updateCurrentNodebalancer;
  this.componentWillUpdate((state) => {
    this.state = { ...this.state, ...state };
  })(props);
}
```
This code makes sure the props and the state are up to date with each other.

At the bottom of the file we have this code that interfaces with React and Redux
```javascript
IndexPage.propTypes = {
  dispatch: PropTypes.func,
  nodebalancers: PropTypes.object,
};

function select(state) {
  return {
    nodebalancers: state.api.nodebalancers,
  };
}
export default connect(select)(IndexPage);
```

And finally inside the render function we can display the nodebalancer configs
```javascript
render() {
  const { nbLabel } = this.props.params;
  const { configs } = this.state.currentNodebalancer._configs;
  console.log('nodebalancer configs ', configs);
```

## Writing a test for the new page you just added and the data you just got

First we need test data so create a new file in `test/data` we can call it `test/data/nodebalancers.js`
```javascript
export const apiTestNodebalancer = {
  // fill this out with data that is returned from the API
}
```

Then we need to add that test data file to the `test/data/index.js` file
```javascript
import { nodebalancers } from './nodebalancers';
```
and
```javascript
[nodebalancers, 'nodebalancer', 'nodebalancers'],
```
you can see where to add these two lines from the context in the file

After that we can add our new test.  The directory structure mimics the `src/` directory structure  
```
cd nodebalancers
mkdir nodebalancer
cd nodebalancer
touch IndexPage.js
```

Then we can start writing a test based off of another test.  Here is a basic boilerplate to get started, you may need some of this, all of this, or more than all of this.
```javascript
import React from 'react';
import sinon from 'sinon';
import { shallow } from 'enzyme';
import { expect } from 'chai';
import { push } from 'react-router-redux';

import { api } from '@/data';

describe('path/to/page/youre/trying/to/test', () => {
  const sandbox = sinon.sandbox.create();

  afterEach(() => {
    sandbox.restore();
  });

  const dispatch = sandbox.stub();

  it('displays page youre trying to test', () => {
    // add in test code here along with expect statements
    // you can grep around the codebase for other examples
  });
});
```

Then we make these additions and change these lines for the nodebalancer case
```javascript
import { IndexPage } from '~/nodebalancers/nodebalancer/layouts/IndexPage';

const { nodebalancers } = api;
```

And change these lines for the nodebalancer case
```javascript
describe('nodebalancers/nodebalancer/IndexPage', () => {
```
```javascript
it('displays nodebalancer configs', () => {
```

## try catch (console.error)