The AE Table requires three inputs: an HTML element, a settings object, and a data array.  The HTML element can be any valid CSS selector while the settings object should describe the data and the AE Table defaults.  The settings object for [this example](http://bl.ocks.org/samussiah/raw/90e524b9ef2fdf8214d491aaca4cd3b3/) appears below:

```javascript
  //Settings object which specifies variable names, group values, filters, and display defaults.
    var settings =
        {variables:
            {'id': 'USUBJID'
            ,'major': 'AESOC'
            ,'minor': 'AEDECOD'
            ,'group': 'ARM'
            ,'details':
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
        ,groups:
            []
        ,filters:
            [   {'value_col': 'AESER'
                ,'label': 'Serious?'}
            ,   {'value_col': 'AESEV'
                ,'label': 'Severity'}
            ,   {'value_col': 'AEREL'
                ,'label': 'Relationship'}]
        ,defaults:
            {'totalCol': 'Show'
            ,'diffCol': 'Show'
            ,'prefTerms': 'Hide'
            ,'maxPrevalence': 0}
        };
```

The CSS selector and settings object can then be passed to the `aeTable()` factory function:

```javascript
  //Initialize AE table with two arguments: an HTML element and a settings object.
    var aeTable = aeTable('body', settings);
```

Having called _aeTable()_, the data array is passed to the _aeTable().init()_ method

```javascript
  //Adverse event data file path with one record per AE as well as rows for any participants
  //without any adverse events
    var dataFile = 'ae_explorer.csv'

  //Read in the data file with d3.csv.
    d3.csv(dataFile, function(error, data) {
      //Initialize the AE table object with the init() method, which takes one argument: an array of data.
        aeTable.init(data);
    });
```

# settings

`object`

an object passed to `aeTable()` which controls four facets of the AE table: input variables, group column values, filter settings, and display defaults

## settings.variables

`object`

an object which informs the AE table and the detail listing:

### variables.id

`string`

participant ID variable name

**default:** `'USUBJID'`

### variables.major

`string`

higher-level term variable name

**default:** `'AEBODSYS'`

### variables.minor

`string`

lower-level term variable name

**default:** `'AEDECOD'`

### variables.group

`string`

group variable name, each value of which displays in its own column in the AE table unless [`settings.groups`](https://github.com/RhoInc/aeexplorer/wiki/AE-Table-Configuration#settingsgroups) is defined

**default:** `'ARM'`

### variables.details

`array`

an array listing each variable to display in the detail listing; if empty or unspecified, all variables in input data file will appear in detail listing

**default:** `[]`

## settings.groups

`array`

an array of objects of the form 1{key: 'value'}1, e.g. 1{key: 'Treatment A'}1; if nonempty, only those groups specified will appear in the AE table

## settings.filters

`array`

an array of objects, one per filter, of the form `{value_col: 'value', label: 'value'}`, e.g. `{value_col: 'AESER', label: 'Serious?'}

## settings.defaults

an array of default settings

### defaults.maxPrevalence

`number`

filters out any higher- and lower-level rows without at least one group rate above specified value

### defaults.totalCol

`string`

specifies whether or not to render a total column

**default:** `'Show'`

### defaults.diffCol

`string`

specifies whether or not to render a column of graphical differences

**default:** `'Show'`

### defaults.prefTerms

`string`

specifies whether or not to initially display all lower-level rows

**default:** `'Hide'`