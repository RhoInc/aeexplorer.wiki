## Creating an Instance

A new AE Explorer is created by calling the _init_ function. The call to the function to produce [this example](http://bl.ocks.org/samussiah/raw/90e524b9ef2fdf8214d491aaca4cd3b3/) is below:

```javascript
  //HTML element in which to render the table (must be valid css)
    var element = 'body';

  //Adverse event data file path with one record per AE as well as rows for any participants
  //without any adverse events
    var dataFile = 'ae_explorer.csv'

  //Settings object which specifies variable names, group values, filters, and display defaults.
    var settings =
        {variables: // Variable name
            {'id': 'USUBJID' // Participant ID
            ,'major': 'AESOC' // Higher-level term
            ,'minor': 'AEDECOD' // Lower-level term
            ,'group': 'ARM' // Group
            ,'details': // Detail listing columns
                ['USUBJID'
                ,'AGE'
                ,'RACE'
                ,'AESTDTC'
                ,'AESTDY'
                ,'AEENDTC'
                ,'AEENDY'
                ,'AETERM'
                ,'AEDECOD'
                ,'AESOC'
                ,'AESER'
                ,'AESEV'
                ,'AEREL']}

        ,groups: // Group value specification of the form {key: value}, e.g. {key: 'Group A'}
            []

        ,filters: // Filter specification of the form {value_col: value, label: value}, e.g. {value_col: 'AESER', label: 'Serious?'}
            [   {'value_col': 'AESER'
                ,'label': 'Serious?'}
            ,   {'value_col': 'AESEV'
                ,'label': 'Severity'}
            ,   {'value_col': 'AEREL'
                ,'label': 'Relationship'}]

        ,defaults: // Display defaults
            {'totalCol': 'Show' // Display total column? <'Show'/'Hide'>
            ,'diffCol': 'Show' // Display difference column? <'Show'/'Hide'>
            ,'prefTerms': 'Hide' // Initially display lower-level term? <'Show'/'Hide'>
            ,'maxPrevalence': 0 // Initial maximum prevalence filter value <0-100>}
        };

  //Initialize AE table with two arguments: an HTML element and a settings object.
    var aeTable = aeTable(element, settings);

  //Read in the data file with d3.csv.
    d3.csv(dataFile, function(error, data) {
      //Initialize the AE table object with the init() method, which takes one argument: an array of data.
        aeTable.init(data);
    });
```

## Settings

The settings object passed to the aeTable function controls four facets of the AE table: input variables, group column values, filter settings, and display defaults.

### Input variables

Users can specify four variables which inform the AE table:

* _id_ (default: 'USUBJID')
* _major_ (default: 'AEBODSYS')
* _minor_ (default: 'AEDECOD')
* _group_ (default: 'ARM')



- _id_ allows the user to select the variable name associated with the individual participant IDs
- _major_ allows the user to select the variable name associated with the system organ class terms 
- _minor_ allows the user to select the variable name associated with the preferred terms  
- _group_ allows the user to select the variable name associated with the grouping variable; data for each group is displayed as a column in the Groups section of the table; selecting “[None]” will collapse all the data into a single column 
- _filters_ allows the user to select which filter options are available to users in the final build of the table
- _details_ allows the user to select which variables are displayed in the _Show Details_ view

## Settings

Users can adjust 3 settings to table display: _groups_, _filterSettings_, and _defaults_.

- _groups_ allows the user to modify details for the groups that will be displayed in the table.  The order of the _groups_ array dictates the order of the columns, "key" sets the group title, "n" sets the population count for the group, and "selected":&lt;true/false&gt; displays/hides the group.
- _filterSettings_ allows the user to set the labels for the filter variables selected; use "key" to delineate the column title in the raw data; use "label" to give the data a human-readable title
- _defaults_ allows the user to set default options for the initial display of three elements
    - _maxPrevalence_ sets prevalence filter (numeric data) for the display (e.g., "5.0" filters data to only show rows where at least one group variable had an incidence of 5% or more)
    - _prefTerms_ sets default display for the nested preferred terms (_minor_ variable); options are to "hide" or "show"
    - _diffCol_ sets default display for the _Difference Between Groups_ column; options are to "hide" or "show"