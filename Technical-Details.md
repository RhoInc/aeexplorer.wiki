## Creating an Instance

A new AE Explorer is created by calling the _init_ function. The call to the function to produce [this example](http://graphics.rhoworld.com/tools/aeexplorer/example1) is below:
     
    //Location to render the table (must be valid css)
    var dataElement = ".graphic-wrapper";

    //File path for the adverse event data set with 1 record per AE with 
    //placeholder rows for participants with no exacerbations)
    var dataPath = "../../../studies/leap/aes/explorer/adae1_leap.csv"

    //Specify column names in the raw data
    var variables = {
        "id":"A_ID",
        "major":"AESOC",
        "minor":"AEPT",
        "group":"TRTC",
        "filters":["AEOUTC","AETRTC","AESEVC","AERELC","AESERC"],
        "details":[]
    };
    
    //Specify settings for groups, filters and display preferences
    var settings = {
        "groups": [
            {"key":"Peanut Avoidance","n":321,"selected":true}, 
            {"key":"Peanut Consumption","n":319,"selected":true}
        ],
        "defaults":{"maxPrevalence":"0.0","prefTerms":"Hide","diffCol":"Show"},
        "filterSettings":[
            {"key":"AEOUTC","label":"Outcome"},
            {"key":"AETRTC","label":"Treatment Required"},
            {"key":"AESEVC","label":"Severity"},
            {"key":"AERELC","label":"Related?"},
            {"key":"AESERC","label":"Serious?"}
        ]
    };

    //Initialize the AE table
    table.init(dataElement, dataPath, variables, settings);

## Variables

Users can adjust 6 variables to display in the table: _id_, _major_, _minor_, _group_, _filters_, and _details_. 

_id_, _major_, _minor_, and _group_ variables are required for the table to build correctly. The builder automatically detects and lists variable names from the data set that is actively loaded in the table.  The options available within a given drop-down menu are the variables from the loaded data set.

- _id_ allows the user to select the variable name associated with the individual participant IDs
- _major_ allows the user to select the variable name associated with the system organ class terms 
- _minor_ allows the user to select the variable name associated with the preferred terms  
- _group_ allows the user to select the variable name associated with the grouping variable; data for each group is displayed as a column in the Groups section of the table; selecting “[None]” will collapse all the data into a single column 
- _filters_ allows the user to select which filter options are available to users in the final build of the table
- _details_ allows the user to select which variables are displayed in the _Show Details_ view

## Settings

Users can adjust 3 settings to table display: _groups_, _filterSettings_, and _defaults_.

- _groups_ allows the user to modify details for the groups that will be displayed in the table if you want to change the default values created when you specified the _group_ variable; use "key" to identify the group title; use "n" to set the population count for the group; use "selected":true to show the group and "selected":false to hide the group
- _filterSettings_ allows the user to set the labels for the filter variables selected; use "key" to delineate the column title in the raw data; use "label" to give the data a human-readable title
- _defaults_ allows the user to set default options for the initial display of three elements
    - _maxPrevalence_ sets prevalence filter (numeric data) for the display (e.g., "5.0" filters data to only show rows where at least one group variable had an incidence of 5% or more)
    - _prefTerms_ sets default display for the nested preferred terms (_minor_ variable); options are to "hide" or "show"
    - _diffCol_ sets default display for the _Difference Between Groups_ column; options are to "hide" or "show"

## Required libraries

The AE explorer has several dependencies:

- jquery
- bootstrap
- jquery-dataTables
- D3. For D3, use version v3.3.6. A change in d3.merge() after that release breaks the AE Table. We plan to update the AE table in a future release. 

```