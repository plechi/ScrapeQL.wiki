**There is no CLI for v0.2 yet.**

ScrapeQL provides a simple CLI interface.

Create an `wikipedia.scrql` file with following content:
```sql
LOAD "http://en.wikipedia.org/wiki/Java_(programming_language)";

SELECT 'table.infobox.vevent' AS info_table_element FROM root;
SELECT EVERY 
   'th' AS info, 
   'td' AS description 
   IN 'tr:has(th[scope=row])' 
   FROM info_table_element 
   INTO info_table;

OUTPUT info_table;
OUTPUT headline;
```

Execute `ScrapeQL-cli-dist.jar` with and load the file into Stdin.

```bash
java -jar ScrapeQL-cli-dist.jar < wikipedia.scrql
```

This produces following JSON output in Stdout:

```json
{
  "info_table" : [ {
    "info" : "Paradigm",
    "description" : "multi-paradigm: object-oriented, structured, imperative, functional, generic, reflective, concurrent"
  }, {
    "info" : "Designed by",
    "description" : "James Gosling and Sun Microsystems"
  }, {
    "info" : "Developer",
    "description" : "Oracle Corporation"
  }, {
    "info" : "Appeared in",
    "description" : "1995; 20 years ago (1995)[1]"
  }, {
    "info" : "Stable release",
    "description" : "Java Standard Edition 8 Update 31 (1.8.0_31) / January 20, 2015; 12 days ago (2015-01-20)"
  }, {
    "info" : "Preview release",
    "description" : "Java Standard Edition 9 Early Access b46 (1.9.0-ea-b46) / January 20, 2015; 12 days ago (2015-01-20)"
  }, {
    "info" : "Typing discipline",
    "description" : "Static, strong, safe, nominative, manifest"
  }, {
    "info" : "Implementation language",
    "description" : "C and C++"
  }, {
    "info" : "OS",
    "description" : "Cross-platform (multi-platform)"
  }, {
    "info" : "License",
    "description" : "GNU General Public License, Java Community Process"
  }, {
    "info" : "Filename extensions",
    "description" : ".java , .class, .jar"
  }, {
    "info" : "Website",
    "description" : "For Java Developers"
  } ]
}
```