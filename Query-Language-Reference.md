A ScrapeQL query usually consists of these three segments:

 - one `LOAD` statement
 - at least one `SELECT` statement
 - at least one `OUTOUT` statement

Every statement must end with a semicolon `;`.

##Expression

Expressions are the basic elements of every `SELECT` statement.

Expression   | Description
-------------|------------
`'selector'` | Selector Expression. See <http://jsoup.org/cookbook/extracting-data/selector-syntax> for possible Selectors
`"string"`   | Fixed string
`variable`   | Previously defined variable
`root`       | Variable with points to the root element. Same as `':root'`
`function()` | Call a function. See [Functions](Functions) for details.

###Alias

You can define an alias by prepending a `AS` statement after the expression.
If you want to reuse expressions, you must provide the `AS` statement. 

Example: `'selector' AS variable_name`

## `LOAD` statement

Syntax `LOAD "<path or url>";`

**Load from URL (default)**: `LOAD "<url>";`
**Load from file**: `LOAD "file:/path/to/file.html";`

## `SELECT [FIRST]` statement

Selects one or more single elements and saves them as variables

Syntax: `SELECT [FIRST] expression [, expression] FROM load_variable;`

Where `load_variable` is either a previously selected variable or `root` as base element.

`SELECT ...` and `SELECT FIRST ...` produce the same result.

## `SELECT EVERY` statement

Parses one or more subelements for a given element and returns them as list. 

Syntax: `SELECT EVERY expression [, expression] IN ['selector' or variable] FROM variable INTO result_variable; 

## `OUTPUT` statement

Marks a variable to be part of the output.

Syntax: `OUTPUT variable;`