#Functions

##Common functions

Name                  | Description
----------------------|------------
`url(value:STRING):STRING`| Loads the text from the given URL.
`concat(value1:ANY, value2:ANY,...valueN:ANY):STRONG`  | Concats all the given Elements. If they are not a `STRING`, they will be converted

##String functions

Name                  | Description
----------------------|------------
`lower(value:STRING):STRING` | Converts the given `STRING` to lower case.
`upper(value:STRING):STRING` | Converts the given `STRING` to upper case.
`regex_replace(input:STRING, regex:STRING, replacement:STRING):STRING` | Replaces all occurrences of `regex` in `input` with `replacement`. See the [Javadoc of replaceAll()](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html#replaceAll-java.lang.String-java.lang.String-) for more infos.
`str_contains(input:STRING, contains:STRING):BOOLEAN` | Returns `TRUE` if `input` contains `contains`.
`str_length(input:STRING):NUMBER` | Returns the length of `input`.
`str_trim(input:STRING):STRING` | Trims whitespace at the front and/or end or `input`.

##Date functions

Name                  | Description
----------------------|------------
`date_format(date:STRING, format:STRING):NUMBER` | Returns the time since 1970-01-01 in milliseconds for the given date and the given format. See the [Javadoc](http://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html) for more infos.

##HTML functions

Name                  | Description
----------------------|------------
`load_html(html:STRING):ELEMENT` | Parses the String `html` as HTML and returns the root Element of the DOM.
`tag_text(element:ELEMENT):STRING` | Returns the text of the tag and all children tags of `element`
`attr(element:ELEMENT, attribute:STRING):STRING` | Returns the attribute with the name `attribute` of the element `element`