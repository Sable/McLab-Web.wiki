Note: we have moved from Django to Node; follow the instructions [[here|Setting-up-local-dev-environment-for-Node]] to get Node working. This page remains here for posterity.

#### Setup

These instructions should work for Linux / OS X. If you're using windows you'll have to make appropriate adaptations.

First clone the repository. **IMPORTANT:** The repository contains the ace-build repository as a submodule, so you must clone with the recursive flag.

    git clone --recursive https://github.com/Sable/McLab-Web.git

Now set up a virtualenv directory (If you don't have virtualenv, you will need to install that before doing this step. See https://virtualenv.readthedocs.org/en/latest/ for installation instructions.)
    
    cd /path/to/mclab-web
    virtualenv mcenv

Activate the virtual environment:

    source mcenv/bin/activate

Install all the python dependencies: 

    pip install -r requirements.txt

Install all the javascript dependencies (If you do not have npm and node, you will need to install them first. See https://docs.npmjs.com/getting-started/installing-node for installation instructions.)

    npm install

We need to set up our django settings file: Copy the example settings file first.

    cp mlweb/settings.py.example mlweb/settings.py

Make sure you have McLab Core and Mc2For somewhere on your computer (see https://github.com/Sable/mclab-core/wiki/Installation for mclab core installation instructions. You can download the Mc2For jar from http://www.sable.mcgill.ca/mclab/projects/mc2for/ or the mc2for github repo.) Edit the newly created `mlweb/settings.py` file and edit the values of `MCLAB_CORE_JAR_PATH` and `MC2FOR_PATH` to point to the two jar files (using absolute paths will save you a lot of headache. Do not use "~" for home directory.)

Before you start the Django server, it needs a little sqlite database. Generate this:

    python manage.py migrate

We need to compile our javascript (because the JS code is written in JSX syntax and uses some ES6 features not yet supported natively by the browser - you should already be familiar with JSX if you have seen a React tutorial.)

    npm start

Wait for a message like `5580706 bytes written to static/bundle.js (7.40 seconds)` - this can take up to a minute. 

`npm start` starts a watch job that will recompile the javascript if you make any change, so it is useful to keep it running. Open a new terminal window where we will start our server!
```
    # Open a new terminal window first
   
    # Go to the cloned repo
    cd /path/to/mclab-web

    # reactivate the virtual environment
    source mcenv/bin/activate
    
    # Start the server. About time!
    python manage.py runserver_plus
```

Django should tell you where it is serving your site (most likely at localhost:8000). Open a browser and go to that address - you should see mclab web running. 

#### Testing everything works

Go through [the testplans.](https://github.com/Sable/McLab-Web/blob/master/testplans.md)

#### Trobleshooting
If the site does not work as expected, you have two logs to help you understand what went wrong - the django logs for any server side trouble (they will be displayed in the same terminal where you started the server.), and the js logs for client side trouble (open up chrome developer console).


