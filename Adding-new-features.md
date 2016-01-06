Currently, McLab Web does two things - Kind Analysis and Compilation to Fortran. You do them by clicking the big blue buttons at the top. If you want to make McLab Web do more things, the easiest way to start is by adding another big blue button. (Someday we will run out of space up there - that will be a very good day.)

#### How to add another big blue button 

Go to [TopNav.react.js](https://github.com/Sable/McLab-Web/blob/master/js/TopNav.react.js#L23) and add another button.

#### "What does this button do"

(Almost) everything in McLab Web happens through firing of actions. Sometimes clicking the big blue buttons only fires a single action ([as seen here in the fortran button](https://github.com/Sable/McLab-Web/blob/3c82d34b30e68518b6b1ded1ee5610c0df8ab363/js/TopNav.react.js#L33)); sometimes clicking the button does more than that (as is done in kind analysis: see [here](https://github.com/Sable/McLab-Web/blob/3c82d34b30e68518b6b1ded1ee5610c0df8ab363/js/TopNav.react.js#L33) and then [here](https://github.com/Sable/McLab-Web/blob/3c82d34b30e68518b6b1ded1ee5610c0df8ab363/js/actions/KindAnalysisActions.js#L37)). When clicking a button does lots of things, it is nicer to put all the mess into a separate `Actions` file in [js/actions](https://github.com/Sable/McLab-Web/tree/master/js/actions).