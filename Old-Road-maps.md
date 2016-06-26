## Old Road Maps

Below are the things already achieved in this project. Many thanks to feedback and contributors!

### Pre 4.1.2

- [x] support latest versions (Eurkea+) of ServiceNow
- [x] add protocol support to use http:// for on-premise setups
- [x] check if the record has been updated on the server before uploading changes and warn the user and cancel the upload (basic conflict management)
- [x] add notification (mac OS) to signify that the upload is complete (or failed)
- [x] ignore hidden files better (Eg. ".DS_Store", ".jshintrc")
- [x] upgrade node binaries to latest versions (currently version "v0.8.25". version here http://nodejs.org/dist/v0.10.37/ needs testing with restify)
- [x] upgrade 3rd party node_modules (except restify)
- [x] upgrade restify or find alternative that works better (restler)
- [x] use standard npm package.json setup to specify 3rd part node_modules
- [x] allow records to be saved in sub-dirs (eg, grouped by table or date created or user created etc.)

Nice to haves
- [x] auto create folder structure for user (```./node-darwin src/app --setup```)
- [x] add record browser to automatically download chosen files (via ```--search``` option)
- [x] option to re-download all files from instance (```./node-darwin src/app --resync```)
- [x] auto download records created or updated by a given user ID (via ```--search``` option)
- [x] notifications are clickable and load the record in the browser
- [x] save meta data received in request for user info (eg, sys_updated_on, sys_updated_by, sys_mod_count, description) (currently viewable in the `.sync_data/` files)
- [x] download records on startup provided by a list (See ```"preLoad"``` in app.config.json)
- [x] add windows support for fancy/OS style notifications
