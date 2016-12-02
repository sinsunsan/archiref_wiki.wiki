More infos about airtbale query format 
https://github.com/Airtable/airtable.js/blob/master/lib/query.js#L96


### More explicit documentation 

In all example {tableId} is to replace by your table Id
In those case the database id is appD26Y6hJLSadC6d and the table id is projects
* Limit number of items per page 
`https://api.airtable.com/v0/{DatabaseId}/{TableId}?pageSize=1`
* Filters items with a title = to a defined value 
https://api.airtable.com/v0/appD26Y6hJLSadC6d/projects?filterByFormula={title}="Ternes"
* Filters items with a integer field > 0
`https://api.airtable.com/v0/appD26Y6hJLSadC6d/projects?filterByFormula={cost}>1000000`