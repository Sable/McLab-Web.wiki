The code, as it stands on January 4, 2016, is not pristine - you will most definitely come across lots of hacks and `TODO` and `FIXME` as you browse the code. Be fearless in making changes whenever you feel something can be done better. 

Here are some rough style guidelines we have tried to follow:

- McLab Web is written in ES6 syntax. [This](https://github.com/elierotenberg/coding-styles/blob/master/es6.md) is ES6 style guide is good - follow loosely.
- To pick out one point from the styleguide - do **not** use `var` in JS. There is no reason ever to use `var`. Either use `const` or use `let`.
- Whitespace: Use spaces, not tabs. Set up your editor to do indentation with spaces. JS code is indented using 2 spaces; Python code is indented using 4 spaces. End each file with a new line. Remove trailing spaces in a line. All of these should be taken care of by your editor. 
- Use immutable data structures from [Immutable.js](https://facebook.github.io/immutable-js/) whenever possible. Prefer immutable records over plain JS objects.
- When writing CSS color properties, try to reuse colors that are already in use.


#### Flux/React guidelines

- [These flux guidelines](https://facebook.github.io/flux/docs/flux-utils.html#best-practices) are very important. The most important part is that only Container React components should listen to store changes, and other React components (called view components) should be passed data using props.

- React components can be declared using a few different syntaxes. The recommended way to define them in McLab Web is using the [ES6 class syntax](https://facebook.github.io/react/docs/reusable-components.html#es6-classes). Simple components can be defined using the [stateless function](https://facebook.github.io/react/docs/reusable-components.html#stateless-functions) syntax. There is no good reason to use the `React.createClass` syntax. 


***

It is worth reiterating that these guidelines are not absolute. Deviate when it makes sense. 