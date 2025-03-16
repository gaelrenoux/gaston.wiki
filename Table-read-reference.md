Quite often, the wishes of the participant will be expressed in a double-entry table. The importing feature can transform this table into a HOCON file.

The table must have the topics in lines, and each person in a column (this may become selectable in the future). To import a table:
```
java -jar target/scala-2.12/gaston-assembly-0.2-SNAPSHOT.jar --from params.conf --from-table table.txt --generate-input
```

The configuration file will hold the information necessary to properly import the table, as well as basic information not present in the tables (settings and slots).

Note that you can use directly the table to generate schedules (by omitting the `--generate-input` option) but this is not recommended. You should generate the input, check it (and possibly modifiy it), then generate schedules using the input.

The parameters for the import are in the `tableSettings` section of the input file. All indexes start at 0 (first line is index 0, second line is index 1, and so on).
- `separator`: Separator between columns on a single line (should be inside quotation marks). Default value is `\t` (tabulation). 
- `persons-row`: Row for the persons' names. Default value is `0` (first row).
- `wishes-start-row`: First row of wishes, typically one because there's the persons' line before. Default value is `1` (wishes start on the second line).
- `persons-start-col`: First column containing a person. Default value is `4`.
- `topic-col`: Column for the topics' names. Default value is `0`. 
- `topic-occurrences-col`: Column for the topics' occurrences (see field `gaston.topics.occurrences`). Default value is empty, all occurrences being let at their default value of `1`. 
- `mandatory-person-col`: Column for a mandatory person on a topic (see field `gaston.persons.mandatory`, there is often only one person per topic). It is not possible to set multiple mandatory persons on a topic in the table, this is something you will have to do by modifying the input file afterwards. Default value is `1`. 
- `min-persons-col`: Column for the min number of persons on a topic (see field `gaston.topics.min`). Default value is empty (topics won't have a specific min). 
- `max-persons-col`: Column for the max number of persons on a topic (see field `gaston.topics.max`). Default value is empty (topics won't have a specific max). 
- `persons-count-add`: A number to add to the min and max number of persons read, because sometimes the mandatory person isn't counted in the table. Default value is `0`. 
- `mandatory-person-weight`: A special weight for a person if it is mandatory on at least one topic (see field `gaston.persons.weight`). Default value is `1`, i.e. same as everyone else. 
- `forbidden-person-marker`: This value in a wish cell indicates that that person is forbidden on that topic (see field `gaston.persons.forbidden`). Default value is `0`.
- `preferences-score-mapping`: An object mapping for each possible text in a wish cell, the associated score. Unknown texts are ignored. Optional, if the field is missing (or set to `null`), the text in the cell will be converted as the number and used (if the text is not a number, it is ignored).

# Example input

```hocon
gaston {
  
  settings {
      default-max-topics-per-slot = 3
  }
  
  table-settings {
      separator = "\t"
      persons-row: 0
      wishes-start-row = 1
      persons-start-col = 4
      topic-col = 0
      topic-occurrence-count-col = null
      mandatory-person-col = 1
      min-persons-col = 2
      max-persons-col = 3
      persons-count-add = 0
      mandatory-person-weight = 1.5
      forbidden-person-marker = 0
      preferences-score-mapping = {
        "+" = 1.0
        "++" = 2.0
        "+++" = 5.0
      }
  }
  
  slots = [
    [
      {
        "name": "D1-afternoon",
        "max-topics": 4
      }, {
        "name": "D1-evening"
      }
    ], [
      {
        "name": "D2-afternoon",
        "max-topics": 4
      }, {
        "name": "D2-evening"
      }
    ]
  ]
}
```