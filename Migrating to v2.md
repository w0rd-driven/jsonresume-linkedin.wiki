Version 2.0 is a slight departure to hopefully improve workflow. Installing a package via NPM only to alter files in the 
node_modules/package folder was a huge smell. Files are now segregated by package core and the user-supplied data, which 
lives in the current directory.

For instance, my resume conversion process used a fork of this package with the `data.js` and `config.js` categories 
section altered to produce a working `resume.json`. With version 2 I started with a blank git repository, created 
`data.json` and `categories.json`, and generated the same `resume.json`. 3 unique files are much easier to manage than 
working around the package contents.

Highlights:
* `fields.js` is removed, replaced by the [url command](commands#url). 
* `config.js` is removed, breaking the [skills category mapping](category-mapping) and the
[API configuration](api-configuration) into their own respective files (`categories.json` in the current directory and 
`api.json` in the package directory respectively). 
* `data.js` in the package directory becomes `data.json` in the current directory. 
* User-supplied data is stored as JSON, requiring little to no knowledge of the Node.js module format. 
* The steps for [gathering LinkedIn data via the developer console](linkedin-data) are identical to v1 with the only 
difference being the data now lives in `data.json`. 

#### Migrating `data.js` to `data.json`

1. Open `data.js` in your favorite text editor. 
2. Copy the `{};` section from `var linkedIn = {};` (this should be a more complex JSON object). 
3. Create/open `data.json` in your favorite text editor in the current directory. 
4. Paste the contents of step #2 into `data.json`.

#### Migrating `config.js` categories to `categories.json`

1. Open `config.js` in your favorite text editor. 
2. Copy the `[]` section from `var categories = [...` (this should be an array of objects, not a singular JSON object 
like `data.js`). 
3. Create/open `categories.json` in your favorite text editor in the current directory. 
4. Paste the contents of step #2 into `categories.json`.
