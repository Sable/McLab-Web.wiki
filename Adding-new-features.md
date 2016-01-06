Currently, McLab Web does two things - Kind Analysis and Compilation to Fortran. You do them by clicking the big blue buttons at the top. If you want to make McLab Web do more things, the easiest way to start is by adding another big blue button. (Someday we will run out of space up there - that will be a very good day.)

#### How to add another big blue button 

Go to [TopNav.react.js](https://github.com/Sable/McLab-Web/blob/master/js/TopNav.react.js#L23) and add another button.

#### What does this button do

(Almost) everything in McLab Web happens through firing of actions. Sometimes clicking the big blue buttons only fires a single action ([as seen here in the fortran button](https://github.com/Sable/McLab-Web/blob/3c82d34b30e68518b6b1ded1ee5610c0df8ab363/js/TopNav.react.js#L33)); sometimes clicking the button does more than that (as is done in kind analysis: see [here](https://github.com/Sable/McLab-Web/blob/3c82d34b30e68518b6b1ded1ee5610c0df8ab363/js/TopNav.react.js#L33) and then [here](https://github.com/Sable/McLab-Web/blob/3c82d34b30e68518b6b1ded1ee5610c0df8ab363/js/actions/KindAnalysisActions.js#L37)). When clicking a button does lots of things, it is nicer to put all the mess into a separate `Actions` file in [js/actions](https://github.com/Sable/McLab-Web/tree/master/js/actions).

#### Fun with dispatcher

The dispatcher is assigned to a global variable [here](https://github.com/Sable/McLab-Web/blob/3c82d34b30e68518b6b1ded1ee5610c0df8ab363/js/app.js#L13) for your amusement. Open up a JS console and execute this, and see wonders happen:

```javascript
debug_dispatcher.dispatch({action: debug_AT.TERMINAL.ADD_NEW_LINE, data: { newLine: 'Do I think? Do I exist?' }})
```

Let's deconstruct this. The dispatcher API can be found [here](https://facebook.github.io/flux/docs/dispatcher.html). Most of the time, the only method you'll be interested in is `dispatch`. It takes in a `payload`, which by convention in McLab Web is a JS object with two properties - `action` (mandatory) and `data` (optional).

The permissible values of `action` are predefined in [js/constants/AT.js](https://github.com/Sable/McLab-Web/blob/master/js/constants/AT.js) (you will have to add new action types here if you're developing new features). We export the whole `AT` module as `debug_AT` [here](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/js/app.js#L16), which is why in the code snippet up there we say `debug_AT` instead of just `AT`. 

So it looks like we are firing an action that adds a new line to the Terminal. How do we know what the format of the data object should be? A quick code search for `AT.TERMINAL.ADD_NEW_LINE` reveals that the only store that consumes this action is [TerminalBufferStore](https://github.com/Sable/McLab-Web/blob/master/js/stores/TerminalBufferStore.js), and by reading the code of the `__onDispatch` method or looking at the comment, we discover that the data object needs to have a `newLine` attribute, which is exactly what we have done up there. 

When developing new features, you may find it convenient to have to ability to fire specific actions with the `debug_dispatcher`. 