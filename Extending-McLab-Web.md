Currently, McLab Web does two things - Kind Analysis and Compilation to Fortran. You do them by clicking the big blue buttons at the top. If you want to make McLab Web do more things, the easiest way to start is by adding another big blue button. (Someday we will run out of space up there - that will be a very good day.)

#### How to add another big blue button 

Go to [TopNav.react.js](https://github.com/Sable/McLab-Web/blob/master/js/TopNav.react.js#L23) and add another button.

#### Fun with dispatcher

(Almost) everything in McLab Web happens through firing of actions. Sometimes cliking the big blue buttons fire the actions right away ([as seen here in the fortran button](https://github.com/Sable/McLab-Web/blob/3c82d34b30e68518b6b1ded1ee5610c0df8ab363/js/TopNav.react.js#L33)); sometimes the client talks to the server before getting busy with the dispatcher (as seen [here] and then [here])