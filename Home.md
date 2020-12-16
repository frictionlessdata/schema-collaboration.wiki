This Wiki is to document the progress of the Tool Fund 2020 Schema Collaboration: https://frictionlessdata.io/blog/2020/07/16/tool-fund-polar-institute/

This is not the documentation of the project (which will be available at https://github.com/frictionlessdata/schema-collaboration/documentation) but notes on how the project is progressing, what's done and what's to come next.

# Log
## Day 1 (04/08/2020)
Setting up the basic Django project, basic infrastructure, datapackage-ui packaging.

In order to have an accessible installation for demos (or for myself) I've chosen to use the free Beginner account on Python Anywhere. Another free option was Heroku but Python Anywhere doesn't require any specific tooling and seems closer to a standard system.

Funnily enough: I started working on schema-collaboration the day that Django 3.1 was released.

**DONE:**
 * Created the Django project, setup PyCharm, created a quick homepage with Bootstrap4
 * Got familiar with Python Anywhere deployments: how to pass environment variables that change between dev and Python Anywhere, Git version display, static files, etc.
 * See the application deployed on https://carles.eu.pythonanywhere.com/
 * Importantly: forked datapackage-ui Frictionless Data repository into my repository, added a gitsubmodule in the schema-collaboration project, now I can package datapackage-ui and serve the new modified code. This is the beginning of "connecting" datapackage-ui with the backend

**TODO:**

Next time working on this project I'll do what's described below. Nothing much in isolation but a step needed to integrate datapackage-ui with schema-collaboration:

 * Install django-rest-framework and generate API endpoints for datapackage-ui to connect to (instead of offering the JSON file to download for the user, it will push it to the server)
 * Tweak datapackage-ui to push files to the server
 * Server side: save the file probably in the Django media area (or object storage minio? file system for now might be easier)

## Day 2 (05/08/2020)
**DONE:**
 * Setup django-rest-framework initial endpoint to receive files. Tested with `curl -v -X POST -H 'Content-Disposition: attachment; filename="filename.jpg"' 'http://localhost:8000/api/upload/' --data @path_to_a_file`
 * django-rest-framework endpoint to save the received (already from datapackage-ui) data into a file on the file server
 * Setup Mysql/Mariadb both in dev and in Ptyhon Anywhere (see variables used in settings.py)
 * Created a basic model (database structure), admin (simple Django UI to see records), list of schemas view (HTML with datatables, highlight, etc) in order to insert "saved" schemas in the database and list them / visualize them
 * Change the view that receives the schema and instead of dumping into the file system it adds it to the database
 * Add a view to display the schema (in the browser, as JSON, or as raw with the content-type application/JSON). This view will be the one used by datapackage-ui to fetch the style

**TODO:**

Next time working on this project (planned 11/08/2020):
 * It would be really good if I could make a request such as: http://127.0.0.1:8000/static/datapackage-ui/index.html?uuid=testtest make datapackage-ui fetch the schema from the recently added "raw get of schema". This might need investigation into how the React components work
 * Setup unit tests runner

## Day 3 (11/08/2020)
**DONE:**
 * datapackage-ui modifications to load a schema from a URL (HTTP GET) instead of from a local file
 * Adapt the schema-list view from the Django application to pass the UUID and then datapackage-ui can load it (currently pressing a button)
 * Save new schemas (POST) or update existing schemas (PUT). I realise that we need to keep a history of edits very importantly when this is going to be used
 * Feedback to the user on Save/Update
 * Removed django-rest-framework. Not needed and it made some operations less transparent
 * In the model Schema the schema field is now a TextField instead of Binary. In the future it might be a JSON


## Day 4 (12/08/2020)
**DONE:**
 * I wanted to know the number of visitors of https://carles.eu.pythonanywhere.com/ . For simplicity in generating and gathering data I preferred to stay away from local logs (sorry my old friend Webalizer), I didn't want to change Django code for tracking, I didn't want to deploy self-hosted services and I wanted to avoid Google Analytics and similar services. I've found (thanks Martin for the link!) [GoatCounter](https://www.goatcounter.com/) and it's exactly what I wanted! Since I'm trying to do everything as openly as possible I've also opened the data for the example instance: https://carles-eu-pythonanywhere-com.goatcounter.com/
 * Setup unit tests (with one unit test so far!), [GitHub Actions](https://github.com/frictionlessdata/schema-collaboration/actions) for running the unit tests, coverall for displaying the coverage (only 75%, this is to be improved next)
 * Spent some time reading https://github.com/frictionlessdata/project/blob/master/rfcs/0006-software-structure.md - good to see these changes!
 * Added unit tests to 95% code coverage. Extremely easy with a small and simple code base!
 * Demo of the application with Lilly
 * Sent email to Evgeny about extending Data Package Creator instead of forking+adding specific code for this project for the "Save to server" and "Load from the server" buttons

## Day 5 (18/08/2020)
**DONE:**
 * Created an issue with a high-level specification to add buttons as an integrator to datapackage-ui: https://github.com/frictionlessdata/datapackage-ui/issues/268
 * Created (twice, where is the first one?) an issue to replace Google Analytics by GoatCounter (discovered while working on schema-collaboration project): https://github.com/frictionlessdata/project/issues/532
 * Solved a csrf issue (enabled for the project, disabled for the API endpoints)
 * Added basic authentication for the data management views
 * Started setting up the management area (sidebar, People list, etc.)
 * Discussion with Jen about UI, features, etc. See [specification-ui](specification-ui)

## Day 6 (19/08/2020)
**DONE:**
 * Added, edited, list people
 * Renamed Schema models to Datapackage (and views, urls, templates, etc.)
 * Added "Collaborators" and name to Dataschema model
 * Edited Dataschema: change name and collaborators
 * Added breadcrumbs to help navigation
 * Listed of the Datapackages for each user
 * Added demo feature to list the datapackage of "Sheldon Cooper"
 * Squashed migrations
 * Deployed on PythonAnywhere (creating the admin user, datamanger user, Sheldon Cooper, create a datapackage for Sheldon Cooper, etc.)

# Next steps
 * Add status of a schema:
  * Create the model and data manager can populate this in the admin (with the external simplified status: draft, in-progress, completed)
  * Modify Datapackage to have a FK to the Status
  * Display the internal status to the data manager
  * Display the external status to the collaborators
 * Start thinking about the comments and TODOs

Next working day: *8th of September*

## Day 7 (08/09/2020)
**DONE:**
 * Wrote mid-tool-fund small summary
 * For the data-manager to send a link to the data package: added integration with https://clipboardjs.com/
 * Added the datapackage status, show it in the lists (management and public), allow to be editable in the forms and displayed in the detail views
 * Showed collaborators in the research list of data packages
 * Added Comments in the Datapackage details (private and not private)

## Day 8 (09/09/2020)
**DONE:**
 * Added Comments in the Datapackage as a Manager and as a collaborator
 * Added message box notification when the comment is correctly added
 * Unit tests for comments (basics)
 * Refactored comments to have the same functionality for management and collaborators
 * Comments for collaborators: cannot be public (hide option and field on the list)
 * Made comments that are not valid, show the errors

## Day 9 (15/09/2020)
**DONE:**
 * Watched part of the previous Frictionless Data community call (https://www.youtube.com/watch?v=HezM-DPB2v4), specially regarding the issue https://github.com/frictionlessdata/project/issues/532
 * Prepared demo for Lilly/Evgeny: fix typos, test happy paths, etc.
 * Improved PDF and Markdown generation code
 * Demo to Lilly and Evgeny
 * Improved template to generate Markdown from datapackage schema

## Day 10 (16/09/2020)
**DONE:**
 * Exported schema to PDF
 * Unit tests schema to Markdown and PDF. Fix Github Workflow to generate the PDF (add Pandoc and related packages)
 * Started setting up the Docker image for the schema-collaboration
 * Docker image working! Using supervisord to run nginx and gunicorn. See next day TODO but good progress on this side

## Day 11 (22/09/2020)
**DONE:**
 * Created two Django commands:
   * Created the data manager user and person
   * Created the data package default status
 * Investigated automatic builds on DockerHub for the image. Not able at the moment. There seems to be two routes:
   * GitHub to push the changes into Docker: for this I would need to enter the Docker login and access token into GithubAction Secrets. I don't have the access to add secrets in https://github.com/frictionlessdata/schema-collaboration/settings
   * Docker to pull from Github. I've granted Docker to the Github repos that I have access (private repos mandatory? I don't like it but not a problem). But when I go to https://hub.docker.com/repository/docker/cpina/schema-collaboration/builds/edit I cannot select frictionless organisation. For future reference, the instructions are: https://docs.docker.com/docker-hub/builds/
 * For now I'll keep doing `docker push cpina/schema-collaboration` in the command line.

## Day 12 (23/09/2020)
**DONE:**
 * Improved Docker instructions (specify variables, docker-compose.yml examples, etc.), ready for production, etc.
 * Improved Docker scripts
 * Notes to myself:
  * To build in ~/git/schema-collaboration: docker build -t cpina/schema-collaboration .
  * To push: docker push cpina/schema-collaboration
 * Added curlylint support (https://www.curlylint.org/) linting of the templates
 * Soon end of the day. The docker packaging and writing documentation for Docker took a bit longer than expected. curlylint took shorter

## Day 13 (29/09/2020)
**DONE**:
 * Investigated changes made by roll from https://github.com/frictionlessdata/datapackage-ui/pull/272#
 * Migrated existing functionality from the fork of datapackage-ui to use external files and overwriting only EditorButtons.js (instead of changing the side bar like before) (see https://github.com/frictionlessdata/schema-collaboration/tree/master/datapackage-ui-schema-collaboration)
 * Wrote https://github.com/frictionlessdata/datapackage-ui/pull/272#issuecomment-700693866 . Remembered how we did in 2012 the citation style editor
 * Set the "title" of the datapackage in the database from the JSON information
 * Added default status for created Datapackages (e.g. to Draft)

## Day 14 (30/09/2020)
**DONE:**
 * Instead of overwriting the EditorButtons component: it creates SchemaCollaborationEditorButtons and passes it on the constructor of `datapackageUi`. It adapts datapackageUi `index.html` to pass the parameter, change the title, etc.
 * Finally the data packages are loaded automatically without the user having to press "Load from Server". Learnt bits of React on the way to this one!
 * Spent time deploying to "production" (test server): https://carles.eu.pythonanywhere.com/ . Unexpected problems on updating the index.html file (which was available locally but not when deployed)
 * Very basic React Toastify implementation: nicer notification when the user saves the datapackage schema in the server

## Day 15 (6/10/2020)
**DONE:**
 * Better technical integration between `schema-collaboration` and `datapackage-ui`. Now `datapackage-ui` is a dependency in the react projects of `schema-collaboration`. From the user point of view is the same but it's easier to maintain in long term.
 * Fixed bugs / problems around react-toastify for the notifications
 * Tested new deployment approach on localhost (obviously) and PythonAnywhere

## Day 16 (7/10/2020)
**DONE:**
 * Re-did the Docker container and tested locally
 * Tested Docker container on a pristine Debian 10 VPS (debugged a few problems with CSRF that also happened on 127.0.0.1 but not localhost, due to Django marking the cookies as 'secure' and the VPS/127.0.0.1 not being under https)
 * Tested Docker container on Heroku (I discovered it yesterday while explaining schema-collaboration in a meetup). Had to adjust the PORT variable and the supervisord user=root (which was not needed anyway) and it worked fine using sqlite3 (but then restarted every 24h) and using Mysql with JawsDB Mysql (ClearDB is too old and Heroku natively supports Postgresql only)

**TODO:**
 * Improve the toaster (bigger and from the top). See commit message 4dd1140aedb263c9da107d04dc184af063104181: need to show a nicer toaster notification, bigger, appearing on the top

## Day 17  (13/10/2020, only working half a day)
Improved small things while testing it for the demo the day after.

**DONE:**
 * Improved Management form of the dataset: checkboxes instead of a list for the status, bigger selection for the collaborators, sort alphabetically when multiple options, etc.
 * Replaced 3 download icon buttons that were cluttering the datapackage list with a drop down button with text for Schema, Markdown and PDF
 * Fixed "Currently deployed version: None" if the git version file didn't exist. Now it says "Unknown"
 * Created a complete schema for the demo (datapackage-ui bug https://github.com/frictionlessdata/datapackage-ui/issues/274 opened and more to do tomorrow, need to check for duplicates)
 * Improved Markdown output (and PDF as well) with more fields for the resources

**TODO:**
 * Open datapackage creator bugs? (missing fields or missing Collaborators roles, etc.)
 * Make optional the "help to login" in the management login page (so it can be properly deployed)
 * Prepare demo ideas a bit more
 * On "Create a Datapackage""

**TODO:**
 * Prepare the demo for the day after. New things to show:

## Day 18 (14/10/2020)
**DONE:**
 * "Create Datapackage": creates it before passing the UUID to datacreator-ui
 * Demo with Lilly and roll:
   * Use "ace_trace_gas_mixing_ratios 	Jen, Les" in live
   * Show the new drop down options
   * Show the toaster
   * Show the "Edit Datapackage" new form (Status is new, Collaborators are sorted, bigger)
   * Show the export different options
   * Show the Docker documentation for deployments
   * datapackage-ui as a dependency!
   * Docker on Heroku tested

## Day 19 (20/10/2020)
**DONE:**
 * User documentation. Big progress: https://github.com/frictionlessdata/schema-collaboration/blob/master/documentation/User.md . Jen to have a read-proof. Taken notes (see TODO) of things to improve.

## Day 20 (21/10/2020, only working half a day)
**DONE:**
 * Deleted "TODO" database model (not used)
 * "Comment object": written the __str__() (useful for the admin section)
 * Renamed People to Collaborators in the code/UI/documentation (not yet the documentation images or the model/database itself)
 * In the login page: deleted (or make it configurable) the data manager username/password
 * Added a button in the datacreator-ui to "Exit" going to the place where the user came from
 * Update the datapackage name when it's saved from the datapackage creator. Previously it only happened the first time

## Day 21 (27/10/2020) (3/4 of a day...)
**DONE**:
 * Fixed PDF generation in the Docker container (dependencies were missing)
 * "Exit package creator": if changes have been made it ask confirmation to the user to continue (lose changes) or do not exit
 * Make error message for login in red
 * Created issues https://github.com/frictionlessdata/schema-collaboration/issues/

## Day 22 (24/11/2020)
**TODO**:
 * Fix comments from Jen
 * Meeting with Lilly

**DONE**:
 * Format datetimes as ISO8601
 * Left hand side bar "Collaborators": enabled for the "Collaborators" section
 * Fixed Private comment text
 * Fix breadcrumb link (was saying "Datapackages" but was linking to "List of Collaborators")
 * In Progress -> In progress
 * Open collaborator views in a new tab. Add icon when opening to a new tab
 * Improve left hand side bar
 * Add button to copy the collaborator's URL in the Datapackage View 
 * Add dropdown button in Datapackage View to group Collaborator actions
 * Add text explanation why the Datapackage name cannot be changed
 * Add "Cancel" button in the forms
 * Open link with a new tab + icon in the Collaborator form
 * Add link to create a collaborator when managing the datapackage
 * If the data manager clicks on private comments: make them private
 * Make homepage 100% configurable (adding settings.HOMEPAGE_FILE and support for this in Docker)

## Day 23 (01/12/2020)
**TODO**:
 * Reported bugs to Datapackage creator
 * Fixed clicking "Exit to Datapackage creator" returning a 404 (if coming from management view of Datapackage)
 * Improved "Frictionless" icon (was too big for some of the buttons that was inside)

## Day 24 (02/12/2020)
**TODO**:
 * Update documentation with new screenshots and text from the comments?
 
**TODO:**
 * Anything from https://github.com/frictionlessdata/schema-collaboration/issues/
 * After Lilly and/or Jen use the system: fix usability issues

## End of tool fund
The schema-collaboration under the umbrella of the tool fund is finished. The final blog post will be published in January and I'll link it from here.

From now on I'll not update this page (as it was intended to keep communication between parts of Frictionless data). Please get in touch (GitHub issues, Discord, email) for any questions or problems with the schema-collaboration: updates will be done.

## Jen's comments
*for Datapackage creator*
 * Reported! #278 In the Data Package Creator: delete "Name" from the Metadata (left hand side panel). Click on "Validate". It says "Data package is valid!" but the Name is a required field. Same with other required fields
 * Reported! In the Data Package Creator: the button "Exit package creator" is not obvious. Perhaps it should say "Manage data package" or "Go to..."
 * Reported! It was reported in #267 In the Data Package Creator: should be possible to add more authors (there is a GitHub issue for this) (with their role, etc.)
 * Reported! Covered by #279 Validate data package names: names of datapackage should only have some characters but the Data Package creator allows any characters (see specs)

*bugs*
 * Exit Data Creator: it failed once (I've seen the uuid to be null)
 
*ideas*
 * Force dataset to have a name? (before creating it?)
 * Comments: would be nice to have a checkbox to say "Done!". There is an issue ticket to deal with TODO lists that would cover this
 * If the dataset is completed: It's still possible to make changes after being published. Should this be this way?

*FIXED*
 * DONE! In "Datapackage detail" (https://carles.eu.pythonanywhere.com/management/datapackage/6bc547c9-c21c-48f2-8e9d-e7bab93f8f1d/) or the main list: https://carles.eu.pythonanywhere.com/management/ use the date using ISO8601 instead of the default Django human format
 * DONE! In the datapackage management (e.g. https://carles.eu.pythonanywhere.com/management/datapackage/6bc547c9-c21c-48f2-8e9d-e7bab93f8f1d/) the help_text for "Private" says "Enable if this comment is going to be visible only by you". It should be "Enable if this comment should only be visible to you"
 * DONE! In Datapackage Manage Edit (e.g. https://carles.eu.pythonanywhere.com/management/datapackage/6bc547c9-c21c-48f2-8e9d-e7bab93f8f1d/edit/) the breadcrumb saying "Datapackages" links to the collaborator list
 * DONE! In https://carles.eu.pythonanywhere.com/datapackage/6bc547c9-c21c-48f2-8e9d-e7bab93f8f1d/ : text to "and then click on "Edit" to make changes to datapackage."
 * DONE! (currently opening in a new tab/window) In https://carles.eu.pythonanywhere.com/management/ if clicking on Options -> Collaborator View : there is no way to go back (Carles note: this is the view of the collaborator, perhaps it should open in a new tab?)
 * DONE! In Progress -> In progress
 * DONE! In the left hand side bar it says "datamanager" (this is the user). Add "User:" in the line above so it's clear that this is not an option but the user
 * DONE! In the Edit view https://carles.eu.pythonanywhere.com/management/datapackage/6bc547c9-c21c-48f2-8e9d-e7bab93f8f1d/edit/ : it is not possible to change the name (it needs to be changed in the Data package creator). Add a help text saying "If you want to change the name, please edit the data package using Data Package Creator. See specification for the required format".
 * DONE! Datapackage breadcrumb: it goes to the collaborator list
 * DONE! In the Edit view like: https://carles.eu.pythonanywhere.com/management/datapackage/6bc547c9-c21c-48f2-8e9d-e7bab93f8f1d/edit/ add a "Cancel" button to go back. Check other Edit views if they miss a cancel button
 * DONE! For anything that it is a collaborator view: open in a new window. Add the "new window icon".
 * DONE! Data package manage (https://carles.eu.pythonanywhere.com/management/datapackage/6bc547c9-c21c-48f2-8e9d-e7bab93f8f1d/edit/): have a link to add a collaborator
 * DONE! On Datapackage detail (https://carles.eu.pythonanywhere.com/management/datapackage/6bc547c9-c21c-48f2-8e9d-e7bab93f8f1d/) have a link to collaborator view
 * DONE! Private comment: clicking it "Private" doesn't make it Private


## Carles's comments
 * DONE! In https://carles.eu.pythonanywhere.com/management/collaborator/list/ the left hand side panel doesn't ahve the "Collaborators" in black (and is the active section)

## Lilly's comments
 * DONE! Datapackage creator ended up with uuid=null . This failed the "Exit"
 * DONE! Login as manager, create a new package: manager should be added a Collaborator
 * "Fixed" via icons indicating that the user is moving out: Collaborator List Page + Collaborator Datapackage Detail: there is no side bar/top bar

