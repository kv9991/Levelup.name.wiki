# Application Instance
Core isomorphic methods of application
## Global
Methods for global variables

### SetQuery
Sets in global instance of state Page Builder (QL) and Page Query

`setQuery([builder: Object], [query: Object])`

### SetPageData
Sets in global instance of state Page Data which was retrieved from Page Builder (QL)

`setPageData([data: Object])`

### SetPageSettings
Sets in global instance of state Page Settings

`setPageSettings([data: Object])`

### SetAccessError
Sets error

`setPageSettings()`

## Common
Methods for every type of entries

### UpdateImage
Updates entry image.

`updateImage([token: String], [typeOfEntry: String], [idOfEntry: String], [image: Buffer])`

### UpdateField
Updates entry field.

`updateField([token: String], [typeOfEntry: String], [idOfEntry: String], [data: {field: String, value: String}]) `

### MakeSearch
Doing global search of every entry type

`makeSearch([query: String])`
