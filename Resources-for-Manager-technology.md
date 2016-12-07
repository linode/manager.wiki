General note: Since this document describes only high-level summaries, any work dependent on specific details noted here should be researched independently. Furthermore this a wiki, so please raise any issues.

## Javascript/ES6

We use a newer edition of Javascript with many new features known (more-or-less) as ES6 (you may also see ES2015). Browsers support the syntax and API of this new standard to varying degrees, so we use a transpiler called [Babel](https://babeljs.io/learn-es2015).

Two good references for learning ES6 syntax (coming from ES5) are Babel's [Learn ES2015](https://babeljs.io/learn-es2015/) and AirBnB's [Javascript Styleguide](https://github.com/airbnb/javascript).

### Async/await, promises and the event loop

Javascript in the browser is more-or-less single-threaded and cooperative (there are exceptions). Cooperative (as opposed to preemptive) threading means that the event loop will not kill the execution of a function but will wait for the function to cede control back to the event loop. Asynchronous actions (like setTimeout, XHR requests, user-initiated events, etc.) send messages to the event queue throughout their lifetime to cede control and enqueue new functions to be processed when the event queue is available. See MDN's [Concurrency model and Event Loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop) for a good starter on the topic.

Promises (introduced formally in ES6) are an abstraction of these asynchronous actions. Better yet, the async and await keywords (actually introduced after ES6) are a syntax extension that allows us to write these asynchronous Promise callbacks so they look synchronous and avoid Javascript's famous callback hell.

## React

[React](https://facebook.github.io/react/) is a library and framework by Facebook. It includes syntax extensions (called [JSX](https://facebook.github.io/jsx/)) so you can write HTML-like tags in your Javascript files can manage its own internal state on a component-basis. (A component is any discrete part of a user interface such as a button, form, or entire web page composed of other components.)

## Redux

We use Redux in conjunction with React to provide one-way data flow that makes it easier for us to reason about our programs in a concurrent setting. Redux provides its own state, asynchronous event loop and queue. Events are queued by "dispatching" a message (called "actions"). When the event loop is ready to handle a particular message, it passes the previous state and the new message to a function that acts on both (called "reducers"). The return result of this function becomes the new state.