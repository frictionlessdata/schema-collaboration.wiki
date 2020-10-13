# specification-ui

I've just talked with @jen-thomas (datamanager role) about what's useful for her, ask for changes, share schemas, etc.

After the data manager logs in, the user can see (**this is a draft example**):
[[/images/list-of-schemas-draft.png]]

## Table changes
 * Change the title from "List of schemas" to "List of data packages"
 * Include "name" in the Schema model. Display it in the list
 * Include "researchers" in the schema model and display it (Many to Many key to Person)
 * New button: "Manage". Data manager then can change the name, add/remove researchers, add comments and TODOs, change the status

## Comments and TODOs
 * Data manager/researchers (it works both ways) will be able to attach "comments" and "TODOs" to a datapackage
 * Data manager/researchers will be able to mark the TODOs as "Done!"
 * Data manager/researchers will be able to mark the TODOs as "Verified!"
 * Possibly when a TODO is being created it should record "Who needs to do it" (it can be a researcher in the project or the datamanager, even the person creating the TODO)

## Status
 * In the Django admin when setting up the application the data manager can define a list of "Status" with a name
 * There are "Status" for the data manager and it reflects three statuses for researchers: "Draft", "In Progress" and "Completed"

## Navigational changes
 * A sidebar on the left hand side. Initial options:
   * Logged-User-Name | Logout
   * Data packages
   * People
