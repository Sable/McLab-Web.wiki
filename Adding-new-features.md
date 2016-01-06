_[This page assumes you're not a total noob at React/Flux. If this assumption is not sound, you should probably see [[React-Flux-Intro]]]_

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

The permissible values of `action` are predefined in [js/constants/AT.js](https://github.com/Sable/McLab-Web/blob/master/js/constants/AT.js): you will have to add new action types here if you're developing new features. We export the whole `AT` module as `debug_AT` [here](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/js/app.js#L16), which is why in the code snippet up there we say `debug_AT` instead of just `AT`. 

So it looks like we are firing an action that adds a new line to the Terminal. How do we know what the format of the data object should be? A quick code search for `AT.TERMINAL.ADD_NEW_LINE` reveals that the only store that consumes this action is [TerminalBufferStore](https://github.com/Sable/McLab-Web/blob/master/js/stores/TerminalBufferStore.js), and by reading the code of the `__onDispatch` method or looking at the comment, we discover that the data object needs to have a `newLine` attribute, which is exactly what we have done up there. 

When developing new features, you may find it convenient to have to ability to fire specific actions with the `debug_dispatcher`.

#### Feeding actions to stores

The primary consumer of all these actions are different stores. Stores hold pieces of application state. For example, [ActiveSidePanelStore](https://github.com/Sable/McLab-Web/blob/master/js/stores/ActiveSidePanelStore.js) holds the information about which side panel is currently open; [FortranCompileConfigStore](https://github.com/Sable/McLab-Web/blob/master/js/stores/FortranCompileConfigStore.js) stores the configuration for Fortran compilation. 

Adding a new feature may require adding several new stores. Stores have no setter methods - you implement an `__onDispatch` method that is invoked whenever any action is fired, and the store state can only be updated inside this method. You create as many getter methods as you need. 

Use [flux-utils](https://facebook.github.io/flux/docs/flux-utils.html) to create stores. [Store](https://facebook.github.io/flux/docs/flux-utils.html#store) is the base store class, and `ReduceStore` and `MapStore` are convenient subclasses for specific use cases. See [js/stores](https://github.com/Sable/McLab-Web/tree/master/js/stores) for the full diversity of stores currently implemented in McLab Web.

#### Containers read data from stores

Containers (aka FluxContainers) (aka React Containers) are the only React components that talk to stores. [CodeContainer](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/js/CodeContainer.react.js) is a good example of a container. A container has a `getStores` method that should return a list of stores it subscribes to.  Any time any of these subscribed stores [emit a change](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/js/stores/OpenFileStore.js#L18), the `calculateState` method of the container gets called. This method gathers all the data from the stores, and returns an object that is [set as the state](https://github.com/facebook/flux/blob/a3399a31a272b6a9baa6ee509c7eae67bd2af005/src/FluxContainer.js#L81) of the React component. Calling `setState` on React components lead to a rerender, so the `render` method of the container is called.

Typically the render method of containers contain minimal logic - most of the complicated logic is deferred to descendent React components. Containers pass data to its children exclusively through props. 


When you create a container, name it `somethingSomethingContainer` so that it's explicit.

#### Other React components components

The non-container React components (aka **View components**) take the passed down props and finally render some HTML (or maybe not - there can be a pretty long chain of React components.) For example, the [FileExplorer](https://github.com/Sable/McLab-Web/blob/master/js/FileExplorer.react.js) gets its props from [FileExplorerContainer](https://github.com/Sable/McLab-Web/blob/master/js/FileExplorerContainer.react.js), and then rendered a bunch of HTML along with other React components like `FileTile` and `FolderTile`.

#### Talking to the server

[Here](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/js/actions/KindAnalysisActions.js#L50) is an example of how McLabWeb communicates with the server to get Kind Analysis results. AJAX communication code is all over the place in the current code base, but for new code we encourage you to put them in an Actions file. 

On the server side, you will handle this request by implementing a view function in [views.py](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/mcserver/views.py) and adding a url route in [urls.py](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/mlweb/urls.py).

#### Note on side panels

If you want a new side panel, you should define a unique key for that panel in [SidePanelKeys.js](https://github.com/Sable/McLab-Web/blob/master/js/constants/SidePanelKeys.js). Then define an `OPEN_PANEL` action for your panel in [AT.js](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/js/constants/AT.js#L42), and add a case in [ActiveSidePanelStore.js](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/js/stores/ActiveSidePanelStore.js#L24) for that open action.

Define a new container and a view component for the panel. The view component should return a `SidePanelBase` component. For an example see [KindAnalysisPanel](https://github.com/Sable/McLab-Web/blob/beccee903c6e323d0577cd862b7eb1c9ce3398be/js/KindAnalysisPanel.react.js#L114),