We create API documentation using [apiDoc](http://apidocjs.com/). This documentation can be viewed by running the server and navigating to /docs/ (e.g. <http://localhost:3000/docs/> on dev) or by opening [this file](https://github.com/Sable/McLab-Web/blob/master/docs/index.html) in a browser.

To add documentation, you first must install apiDoc by running sudo npm install apidoc -g. Documentation is stored in [the index.js file](https://github.com/Sable/McLab-Web/blob/master/mcnode/app/route/index.js), so go there to add documentation. 

Documentation can then be built by running

    npm run make_docs

to build the docs once, or 

    npm run watch_docs

to continuously build the docs.
