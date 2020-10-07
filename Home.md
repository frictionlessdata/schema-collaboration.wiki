This Wiki is to document the progress of one of the Tool Fund 2020 Schema Collaboration: https://frictionlessdata.io/blog/2020/07/16/tool-fund-polar-institute/

This is not the documentation of the project (it will be in https://github.com/frictionlessdata/schema-collaboration/documentation) but notes on how the project is progressing, what's done, what's next.

# Log
## Day 1 (04/08/2020)
Setting up the basic Django project, basic infrastructure, datapackage-ui packaging.

In order to have an accessible installation for demos (or for myself) I've chosen to use the free Beginner account on Python Anywhere. Another free option was Heroku but Python Anywhere doesn't require any specific tooling and seems closer to a standard system.

Fun enough: I started working on schema-collaboration the day that Django 3.1 has been released.

**DONE:**
 * Created the Django project, setup PyCharm, create a quick homepage with Bootstrap4
 * Got familiar with Python Anywhere deployments: how to pass environment variables that changes between dev and Python Anywhere, Git version display, static files, etc.
 * See the application deployed on https://carles.eu.pythonanywhere.com/
 * Importantly: forked datapackage-ui Frictionless Data repository into my repository, added a gitsubmodule in the schema-collaboration project, now I can package datapackage-ui and serve the new modified code. This is the beginning to "connect" datapackage-ui with the backend

**TODO:**

Next time working on this project I'll do what's describe below: nothing much in isolation but a step needed to integrate datapackage-ui in schema-collaboration:

 * Install django-rest-framework and generate API endpoints for datapackage-ui to connect to (instead of offering the JSON file to download for the user will push it into the server)
 * Tweak datapackage-ui to push files to the server
 * Server side: save the file probably in the Django media area (or object storage minio? file system for now might be easier)

## Day 2 (05/08/2020)
**DONE:**
 * Setup django-rest-framework initial endpoint to receive files. Tested with `curl -v -X POST -H 'Content-Disposition: attachment; filename="filename.jpg"' 'http://localhost:8000/api/upload/' --data @path_to_a_file`
 * django-rest-framework endpoint to save the received (already from datapackage-ui) data into a file in the file server
 * Setup Mysql/Mariadb both in dev and in Ptyhon Anywhere (see variables used in settings.py)
 * Created a basic model (database structure), admin (simple Django UI to see records), list of schemas view (HTML with datatables, highlight, etc) in order to insert "saved" schemas in the database and list them / visualize them
 * Change the view that receive the schema and instead of dumping into the file system it adds it into the database
 * Add a view to display the schema (in the browser, as JSON, or as raw with the content-type application/JSON). This view will be the one used by datapackage-ui to fetch the style

**TODO:**

Next time working on this project (planned 11/08/2020):
 * It would be really good if I could make that a request like: http://127.0.0.1:8000/static/datapackage-ui/index.html?uuid=testtest makes datapackage-ui to fetch the schema from the recently added "raw get of schema". This might need investigation on how the React components work
 * Setup unit tests runner

## Day 3 (11/08/2020)
**DONE:**
 * datapackage-ui modifications to load a schema from a URL (HTTP GET) instead of from a local file
 * Adapt the schema-list view from the Django application to pass the UUID and then datapackage-ui can load it (currently pressing a button)
 * Save new schemas (POST) or update existing schemas (PUT). I realise that we need to keep history of edits very importantly when this is going to be used
 * Feedback to the user on Save/Update
 * Removed django-rest-framework. Not needed and it made some operations less transparent
 * In the model Schema the schema field is now a TextField instead of Binary. In the future it might be a JSON


## Day 4 (12/08/2020)
**DONE:**
 * I wanted to know the number of visitors of https://carles.eu.pythonanywhere.com/ . For simplicity in generating and gathering data I preferred to stay away from local logs (sorry my old friend Webalizer), I didn't want to change Django code for tracking, I didn't want to deploy self-hosted services and I wanted to avoid Google Analytics and similar services. I've found (thanks Martin for the link!) [GoatCounter](https://www.goatcounter.com/) and it's exactly what I wanted! Since I'm trying to do everything as open as possible I've also opened the data for the example instance: https://carles-eu-pythonanywhere-com.goatcounter.com/
 * Setup unit tests (with one unit test so far!), [GitHub Actions](https://github.com/frictionlessdata/schema-collaboration/actions) for running the unit tests, coverall for displaying the coverage (only 75%, this is to be improved next)
 * Spent some time reading https://github.com/frictionlessdata/project/blob/master/rfcs/0006-software-structure.md - good to see these changes!
 * Add unit tests to 95% code coverage. Extremely easy with a small and simple code base!
 * Demo of the application with Lilly
 * Send email to Evgeny about extending Data Package Creator instead of forking+adding specific code for this project for the "Save to server" and "Load from the server" buttons

## Day 5 (18/08/2020)
**DONE:**
 * Created an issue with a high-level specification to add buttons as an integrator to datapackage-ui: https://github.com/frictionlessdata/datapackage-ui/issues/268
 * Created (twice, where is the first one?) an issue to replace Google Analytics by GoatCounter (discovered while working on schema-collaboration project): https://github.com/frictionlessdata/project/issues/532
 * Solve a csrf issue (enabled for the project, disabled for the API endpoints)
 * Add basic authentication for the data management views
 * Start setting up the management area (sidebar, People list, etc.)
 * Discussion with Jen about UI, features, etc. See [specification-ui](specification-ui)

## Day 6 (19/08/2020)
**DONE:**
 * Add, edit, list people
 * Rename Schema models to Datapackage (and views, urls, templates, etc.)
 * Add "Collaborators" and name to Dataschema model
 * Edit Dataschema: change name and collaborators
 * Add breadcrumbs to help navigation
 * List of the Datapackages per a user
 * Add demo feature to list the datapackage of "Sheldon Cooper"
 * Squash migrations
 * Deploy in PythonAnywhere (creating the admin user, datamanger user, Sheldon Cooper, create a datapackage for Sheldon Cooper, etc.)

# Next steps
 * Add status of a schema:
  * Create the model and data manager can populate this in the admin (with the external simplified status: draft, in-progress, completed)
  * Modify Datapackage to have a FK to the Status
  * Display the internal status to the data manager
  * Display the external status to the collaborators
 * Start thinking on the comments and TODOs

Next working day: *8th of September*

## Day 7 (08/09/2020)
**DONE:**
 * Write mid-tool-fund small summary
 * For the data-manager to send a link to the data package: add integration with https://clipboardjs.com/
 * Add the datapackage status, show it in the lists (management and public), allow to be editable in the forms and displayed in the detail views
 * Show collaborators in the research list of data packages
 * Add Comments in the Datapackage details (private and not private)

## Day 8 (09/09/2020)
**DONE:**
 * Add Comments in the Datapackage as a Manager and as a collaborator
 * Add message box notification when the comment is correctly added
 * Unit tests for comments (basics)
 * Refactor comments to have the same functionality for management and collaborators
 * Comments for collaborators: cannot be public (hide option and field on the list)
 * Make comments that are not valid to show the errors

## Day 9 (15/09/2020)
**DONE:**
 * Watched part of the previous Frictionless Data community call (https://www.youtube.com/watch?v=HezM-DPB2v4), specially regarding the issue https://github.com/frictionlessdata/project/issues/532
 * Prepare demo for Lilly/Evgeny: fix typos, test happy paths, etc.
 * Improve PDF and Markdown generation code
 * Demo to Lilly and Evgeny
 * Improve template to generate Markdown from datapackage schema

## Day 10 (16/09/2020)
**DONE:**
 * Export schema to PDF
 * Unit tests schema to Markdown and PDF. Fix Github Workflow to generate the PDF (add Pandoc and related packages)
 * Start setting up the Docker image for the schema-collaboration
 * Docker image working! Using supervisord to run nginx and gunicorn. See next day TODO but good progress on this side

## Day 11 (22/09/2020)
**DONE:**
 * Created two Django commands:
   * Create the data manager user and person
   * Create the data package default status
 * Investigated automatic builds on DockerHub for the image. Not able at the moment. There seems to be two routes:
   * GitHub to push the changes into Docker: for this I would need to enter the Docker login and access token into GithubAction Secrets. I don't have the access to add secrets in https://github.com/frictionlessdata/schema-collaboration/settings
   * Docker to pull from Github. I've granted Docker to the Github repos that I have access (private repos mandatory? I don't like it but not a problem). But when I go to https://hub.docker.com/repository/docker/cpina/schema-collaboration/builds/edit I cannot select frictionless organisation. For future reference, the instructions are: https://docs.docker.com/docker-hub/builds/
 * For now I'll keep doing `docker push cpina/schema-collaboration` in the command line.

## Day 12 (23/09/2020)
**DONE:**
 * Improve Docker instructions (specify variables, docker-compose.yml examples, etc.), ready for production, etc.
 * Improve Docker scripts
 * Notes to myself:
  * To build in ~/git/schema-collaboration: docker build -t cpina/schema-collaboration .
  * To push: docker push cpina/schema-collaboration
 * Added curlylint support (https://www.curlylint.org/) linting of the templates
 * Soon end of the day. The docker packaging and writing documentation for Docker took a bit longer than expected. curlylint took shorter

## Day 13 (29/09/2020)
**DONE**:
 * Investigate changes made by roll from https://github.com/frictionlessdata/datapackage-ui/pull/272#
 * Migrate existing functionality from the fork of datapackage-ui to use external files and overwriting only EditorButtons.js (instead of changing the side bar like before) (see https://github.com/frictionlessdata/schema-collaboration/tree/master/datapackage-ui-schema-collaboration)
 * Wrote https://github.com/frictionlessdata/datapackage-ui/pull/272#issuecomment-700693866 . Remembered how we did in 2012 the citation style editor
 * Set the "title" of the datapackage in the database from the JSON information
 * Add default status for created Datapackages (e.g. to Draft)

## Day 14 (30/09/2020)
**DONE:**
 * Instead of overwriting the EditorButtons component: it creates SchemaCollaborationEditorButtons and passes it on the constructor of `datapackageUi`. It adapts datapackageUi `index.html` to pass the parameter, change the title, etc.
 * Finally the data packages are loaded automatically without the user having the press "Load from Server". Learnt bits of React on the way to this one!
 * Spent time deploying to "production" (test server): https://carles.eu.pythonanywhere.com/ . Unexpected problems on updating the index.html file (which was available locally but not when deployed)
 * Very basic React Toastify implementation: nicer notification when the user saves the datapackage schema in the server

## Day 15 (6/10/2020)
**DONE:**
 * Better technical integration between `schema-collaboration` and `datapackage-ui`. Now `datapackage-ui` is a dependency in the react projects of `schema-collaboration`. From the user point of view is the same but it's easier to maintain in long term.
 * Fixed bugs / problems around react-toastify for the notifications
 * Test new deployment approach on localhost (obviously) and PythonAnywhere

## Day 16 (7/10/2020)
**DONE:**
 * Re-did the Docker container and tested locally
 * Tested Docker container on a pristine Debian 10 VPS (debugged a few problems with CSRF that also happened on 127.0.0.1 but not localhost, due to Django marking the cookies as 'secure' and the VPS/127.0.0.1 not being under https)
 * Tested Docker container on Heroku (I discovered it yesterday while explaining schema-collaboration in a meetup). Had to adjust the PORT variable and the supervisord user=root (which was not needed anyway) and it worked fine using sqlite3 (but then restarted every 24h) and using Mysql with JawsDB Mysql (ClearDB is too old and Heroku natively supports Postgresql only)

**TODO:**
 * Improve the toaster (bigger and from the top). See commit message 4dd1140aedb263c9da107d04dc184af063104181: need to show a nicer toaster notification, bigger, appearing on the top
 * If I've tested this on Heroku: it would be nice to see if it works on Dokku (never used Dokku)
 * In the login page: delete (or make it configurable) the data manager username/password
 * If the datapackage-ui in schema-collaboration is launched without uuid: warn the user (hopefully a developer testing it, seeing network requests to /Null confused me)
 * Jen (real data manager) will play with the system and identify issues

## Day 17 (13/10/2020)
**TODO:**
 * Prepare the demo for the day after. New things to show:
  * Markdown, PDF exports (need to prepare a nice dataset)
  * Docker documentation for deployments
  * datapackage-ui as a dependency
  * Toaster
  * Docker on Heroku

## Day 18 (14/10/2020)
**TODO:**
 * Demo with Lilly and roll

# Next bigish tasks
 * Test with Jen / improvements
 * Add missing required fields in datapackage-ui
 * Plan, implement saving a data file/sample for validation
 
# Future ideas
 * Add TODOs? (like comments but with a checkbox to mark them as "Done!" and "Verified!")
