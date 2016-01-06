The code, as it stands on January 4, 2016, is not pristine - you will most definitely come across lots of hacks and `TODO` and `FIXME` as you browse the code. Be fearless in making changes whenever you feel something can be done better. 

Here are some rough style guidelines we have tried to follow:

- McLab Web is written in ES6 syntax. [This](https://github.com/elierotenberg/coding-styles/blob/master/es6.md) is ES6 style guide is good - follow loosely.
- To pick out one point from the styleguide - do **not** use `var` in JS. There is no reason ever to use `var`. Either use `const` or use `let`.
- Use ES6 `import` syntax instead of `require`.
- Whitespace: Use spaces, not tabs. Set up your editor to do indentation with spaces. JS code is indented using 2 spaces; Python code is indented using 4 spaces. End each file with a new line. Remove trailing spaces in a line. All of these should be taken care of by your editor. 
- Use immutable data structures from [Immutable.js](https://facebook.github.io/immutable-js/) whenever possible. Prefer immutable records over plain JS objects.
- When writing CSS color properties, try to reuse colors that are already in use.


#### Flux/React guidelines

- [These flux guidelines](https://facebook.github.io/flux/docs/flux-utils.html#best-practices) are very important. The most important part is that only Container React components should listen to store changes, and other React components (called view components) should be passed data using props.

- React components can be declared using a few different syntaxes. The recommended way to define them in McLab Web is using the [ES6 class syntax](https://facebook.github.io/react/docs/reusable-components.html#es6-classes). Simple components can be defined using the [stateless function](https://facebook.github.io/react/docs/reusable-components.html#stateless-functions) syntax. There is no good reason to use the `React.createClass` syntax. 

- Stores should go into the `js/stores` directory. Constants should go into the `js/constants` directory. If you decide to separate out actions, they should go into `js/actions` directory. React components are all in the root `js/` directory - it probably makes sense make a `js/react` directory but @deepanjanroy was too lazy. 

#### Developing new features / fixing bugs

- When you develop a new feature / fix a bug, add a section to [the testplan](https://github.com/Sable/McLab-Web/blob/master/testplans.md) describing how someone would test your feature.
- If testing your features requires any file, add it to the repository. Try not to have tests like "Upload a valid matlab file and do this and that". No I don't have a valid matlab file - give me the file you tested with. 
- If you decide to write automated tests, add instructions about how to run the tests in the test plan and clearly describe what it is testing. 


***

It is worth reiterating that these guidelines are not absolute. Deviate when it makes sense. 