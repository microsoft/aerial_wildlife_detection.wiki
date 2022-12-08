Please follow these instructions below whenever you create, or modify, code within AIDE.


# Code organization

AIDE's core functionality is separated into individual [Modules](https://github.com/microsoft/aerial_wildlife_detection/tree/master/modules) that contain both Web frontend and server backend implementations for specific parts of the code. For example, the `LabelUI` module includes JavaScript files for the actual Web labeling interface and Python scripts for querying, sending, receiving, and saving user annotations and AI model predictions between the database and the client. In addition, it contains a few static files used for the frontend.

Modules are organized according to the following structure:

```
<ModuleName>
  __init__.py
  app.py            # this contains a class containing functions for Web requests (as per bottle.py Web server)
  backend
    __init__.py
    middleware.py   # this contains a class that performs the actual functionality promised in app.py, as well as data I/O
  static            # Web frontend files for this specific module, if existing (the entire folder "static" and sub-parts are all optional)
    css
      file.css
    img
      img1.png      # e.g., UI button images
    js
      file1.js      # Web front-end logic (make sure to name files more intelligently than this example)
    templates       # HTML files go here
      module.html
```
Furthermore, each Module must be registered in the [Module Registry](https://github.com/microsoft/aerial_wildlife_detection/blob/master/modules/__init__.py).



# AIDE version identifier

Modify the AIDE version identifier in the file [constants/version.py](https://github.com/microsoft/aerial_wildlife_detection/blob/master/constants/version.py). Please follow the precise format:
`<major>.<minor>.<yymmdd><build>`
where:
* `<major>`: the major version of AIDE. Do not change this on your own; it only gets incremented with implementation of major new functionality.
* `<minor>`: the minor version of AIDE. Likewise only change in accordance with the main developer; this gets incremented upon a sufficient number of updates, bug fixes, etc.
* `<yymmdd>` **(to be updated)**: set this to the current date (two-digit year, month, day of the month) whenever you commit and push changes to the repository.
* `<build>` **(to be updated)**: in case multiple changes are committed on the same day (and only then), add a lowercase letter of the extra build, starting with `b`. If you are the first to make changes on a particular day, you do not need to put anything here (also no `a`).

So, for example, a version identifier of `2.1.210929c` means the following:
* AIDE is running in version 2.1
* The latest changes have been made on September 29, 2021
* This is the third commitment of code on that very day (letter `c`)

**NOTE:** it is very important to keep these conventions, also because the version serial is queried during launch of AIDE from all machines (database, AIWorkers, external modules, etc.).


# Code update behavior

AIDE will not always reflect your code changes immediately. To see the effect of your modifications, always perform the following step(s), depending on which type of code you have changed:
* Database schema: implement your changes to the database in SQL string format in the [migration script](https://github.com/microsoft/aerial_wildlife_detection/blob/master/setup/migrate_aide.py). **VERY IMPORTANT:** always do this by appending the correct SQL line at the end of the list at the top of the script. Your line **MUST** be executable an arbitrary number of times in a row without throwing errors or making unwanted modifications. Make sure to check previous changes for possible conflicts with your modifications. Finally, update AIDE's version number as explained above (only then will the changes be applied to the database).
* Python code: restart AIDE after your modifications to see their effect.
* Javascript code, images, stylesheets: empty the cache of your browser window and reload the page. Update AIDE's version number before you commit; the version number change will force the Web browser of users to reload the most recent file.
* HTML page templates: restart AIDE after your modifications to see their effect (templates are loaded into system memory upon startup).


# Author acknowledgment

If you contribute to the development of AIDE, please add your name in the following places:
* On the [About page](https://github.com/microsoft/aerial_wildlife_detection/blob/master/modules/StaticFiles/static/templates/about.html#L151) (please apply the same formatting as in the existing entries; use common sense on the length of your description).
* At the top of each of the code file(s) you modified (append your name on the list of existing names). Please also change the year at this position if you find it outdated (format example: "2019-21 First Last, First Last, ...").



# Coding style

**Starting with v3.0, the default PyLint conventions will be used.** 
Transition to these conventions will take a long time and code will not explicitly be refactored, but gradually adapted instead. Conventions will mostly be followed, with the following exceptions where needed:
* Using the generic class `Exception` is permitted
* String `.format()` commands will be used in lieu of f-string formatting when dict values need to be accessed (to avoid mixups of single and double quotes)
* `TODO` flags are permitted
* Errors about too many arguments or too many lines in module are ignored

More conventions are to follow; the list below is not yet complete.

## Python

* Use four spaces for each indentation level. Do not use tabstops.
* Leave two empty lines after each function, also within object classes.
* Always use single quotes (') for strings and three single quotes (''') for comment blocks at the start of each function as well as multi-line strings (e.g., for SQL statements).
* Mark temporary solutions, unimplemented parts, and the like, with flag `#TODO: comment`.
* Use underscore case notation if possible (note: until v3.0, AIDE used camel case due to the author's original Java background; sorry about that).
* For SQL access, make sure to use psycopg2's proper formatting scheme to substitute variable names and provide values. **NEVER, EVER blindly insert values into the string directly or use the `.format()` command on the string!** This opens the door for SQL injection attacks.
* Add a header at the top of each `.py` file with at least the year of creation and your name; optionally a brief description if applicable. Also do this for `__init__.py` files.


## JavaScript

* Use strict equality comparison (`===`) whenever possible.
* Use the latest format with `class` and `constructor` keywords.


# Committing

* Make sure that your name is correctly registered within git and GitHub and clearly visible for each commit you make.
* Provide a brief explanation as a message in the commit statement. Do not exceed 50 characters. If some aspect of your coding is still incomplete (work in progress), mark this with prefix `[WIP]` in the commit message.