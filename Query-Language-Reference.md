The Structure of a query is very similar to SQL.

Statements in `[]` are optional or you can select between all comma separated statements.

```
SELECT [*,alias.*,alias.column]
FROM (
    LOAD $('selector') [AS column] [, $('other_selector') [AS other_column]]
    FROM load_function([function(),'string',TXT>>>long string with line breaks<<<TXT]) [$('base_selector')]
) AS alias, [<next load statement>]
[WHERE expression=value]
```