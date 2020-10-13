# datapackage-ui notes
The schema-collaboration tool fund relies on datapackage-ui (https://github.com/frictionlessdata/datapackage-ui).

These are notes on how to build or deploy datapackage-ui in the context of the schema-collaboration Tool Fund. For datapackage-ui documentation please refer to its documentation.

schema-collaboration has a submodule with a fork of datapackage-ui (https://github.com/cpina/datapackage-ui). I'll create PRs if changes in datapackage-ui are needed.

My notes are used on a Debian system with a node from their website in ~/bin/nodejs (Debian's nodejs was too old)

## Build in a new directory
```
git clone https://github.com/frictionlessdata/datapackage-ui`
cd datapackage-ui
npm ci
npm run build	# This will leave in dist/ the output
npm run dev 	# This will build and execute a browser with the changes
npm run test	# Execute unit tests
```

## Fix formatting style
```
npx prettier --write src/components/EditorSidebar.js
```
