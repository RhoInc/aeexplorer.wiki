## Creating an Instance

A new AE Explorer is created by calling the _init_ function. The call to the function to produce [this example](http://graphics.rhoworld.com/tools/aeexplorer/example1) is below:

    var dataElement = ".graphic-wrapper";

    var dataPath = "../../../studies/leap/aes/explorer/adae1_leap.csv"

    var variables = {
        "id":"A_ID",
        "major":"AESOC",
        "minor":"AEPT",
        "group":"TRTC",
        "filters":["AEOUTC","AETRTC","AESEVC","AERELC","AESERC"],
        "details":[]
    };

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

    table.init(dataElement, dataPath, variables, settings);

## Variables

Users can adjust 6 variables to display in the table: _ID_, _System Organ Class_, _Preferred Term_, _Group_, _Filters_, and _Details_. 

_ID_, _System Organ Class_, _Preferred Term_, and _Group_ variables are required for the table to build correctly. The builder automatically detects and lists variable names from the data set that is actively loaded in the table.  The options available within a given drop-down menu are the variables from the loaded data set.

- _ID_ allows the user to select the variable name associated with the individual participant IDs
- _System Organ Class_ allows the user to select the variable name associated with the system organ class terms 
- _Preferred Term_ allows the user to select the variable name associated with the preferred terms  
- _Group_ allows the user to select the groups you want to compare in the Groups columns of the table. Select “[None]” for collapsed study-wide rates in a single column. 
- _Filters_ allows the user to select which filter options are available to users in the final build of the table
- _Details_ allows the user to select which variables are displayed in the Show Details view

## Settings

Users can adjust 3 settings to table display: _Group Settings_, _Filter Settings_, and _Display Defaults_.

- _Group Settings_ allows the user to toggle on/off groups to be displayed in the table. 
- _Filter Settings_ allows the user to set the labels for the filter variables selected (see UR3.4). Leaving the box blank will default to the variable name in the data set. 
- _Display Defaults-Maximum prevalence_ allows the user to determine the default table view for the prevalence filter 
- _Display Defaults-Preferred Terms_ allows the user to set the nested Preferred Term rows are to hide or show by default 
- _Display Defaults-Difference Column_ allows the user to set the Difference Column to hide or show by default. 
