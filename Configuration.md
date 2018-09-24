# Overview
The most straightforward way to customize an AE Explorer is by using a settings object whose properties describe the chart's behavior and appearance. Parameters for the `settings` object are described in detail below. All defaults can be over-written by users when creating an AE Explorer. 

# settings

`object`

Objects passed to `aeTable()` which controls the settings and appearance of the output. 

## settings.variables

`object`

Objects that specify how to map columns from the data file to the chart settings.

### variables.id

`string`

Participant ID variable name

**default:** `'USUBJID'`

### variables.major

`string`

Higher-level term variable name

**default:** `'AEBODSYS'`

### variables.minor

`string`

Lower-level term variable name

**default:** `'AEDECOD'`

### variables.group

`string`

Group variable name, each value of which displays in its own column in the AE Explorer unless [`settings.groups`](https://github.com/RhoInc/aeexplorer/wiki/Configuration#settingsgroups) is defined  

**default:** `'ARM'`

### variables.details

`array` of `objects`

An array listing each variable to display in the detail listing; if empty or unspecified, all variables in input data file will appear in detail listing

**default:** `[]`

#### details[].value_col
`character`

Field in the `data` object to be in the details table

### details[].label
`character`

Label for the details table header  

### variables.filters
`array of objects`

An array listing each variable with which to filter the data

**default:** 
```
[   
  {
    'value_col': 'AESER',
     'label': 'Serious?',
     'type':'event',
     'start':[]
  },
  {
    'value_col': 'AESEV',
    'label': 'Severity',
    'type':'event',
    'start':[]
  },
  {
    'value_col': 'AEREL',
    'label': 'Relationship',
    'type':'event',
    'start':[]
  },
  {
    'value_col': 'AEOUT',
    'label': 'Outcome',
    'type':'event',
    'start':[]
  }
]
```

#### filters[].value_col
`character`

Field in the `data` object to be used for the filter; all values treated as categorical 

#### filters[].label
`character`

Label for the filter  

#### filters[].type
`character`

Variable type, event-level or participant-level, e.g.

```
var settings = 
filters: [
  {'value_col': 'SITEID','label': 'Site ID','type': 'participant' },
  {'value_col': 'AESER','label': 'Serious AE?','type': 'event' }
]
```

#### filters[].start
`array` of `characters`

Initial values on which the input sata will be filtered; no values are filtered and all values are shown if start is empty or false-y  
 
## settings.variableOptions
`object`

Allows users to specify options for the 4 key data mapping settings (`id`, `major`, `minor`, `group`) defined in the `variable` object above. Whenever more than one option is specified for a setting, an interactive control is added allowing users to update the chart after it is drawn. Added in v3.3.0.

**default:**
```
 variableOptions: {
        id: [],
        major: [],
        minor: [],
        group: []
    },
```

## settings.groups
`array` of `objects` or `strings`

An array specifying which levels of `settings.variables.group` will appear as columns in the AE Explorer. If more levels are specified than `config.defaults.maxGroups` levels, the chart will throw an error and will not render. The array elements should be formatted as either strings (e.g. `["Placebo", "Treatment A"]`) or objects with a key value matching the group level (e.g. `[{key:"Placebo"},{"key":"Treatment A"}]`)

**default:** `[]` (all possible levels are used)

## settings.defaults

An object containing default settings affecting the appearance of the tables and defining other miscellaneous settings

### defaults.maxPrevalence

`number`

Filters out any higher- and lower-level rows without at least one group rate above specified value

**default:** `0`

### defaults.diffCol

`boolean`

Specifies whether or not to render a column of graphical incidence differences

**default:** `true`

### defaults.totalCol

`boolean`

Specifies whether or not to render a column of overall rates across all groups 

**default:** `true`

### defaults.groupCols

`boolean`

Specifies whether or not to render columns for each group

**default:** `true`


### defaults.prefTerms

`boolean`

Specifies whether or not to initially display all lower-level rows

**default:** `false`

### defaults.maxGroups

`number`

Maximum number of group levels allowed; display gets ugly with more than a handful of columns and browser performance deteriorates quickly (and may lock up) after a few dozen levels 

**default:** `6`

### defaults.placeholderFlag

`object`

Object that specifies how to identify placeholder rows for participants with no AEs 

**default:** `{'value_col':"AEBODSYS", 'values':["NA"]}`

### defaults.summarizeBy
`character`

Specifies whether to show "participant" rates or "event" rates by default

**default:** `"participant"`

### defaults.webchartsDetailTable
`boolean`

Specifies whether to renderer the details table using a webcharts table with search and sort capabilities (as opposed to the simple default table without interactivity). Added in v3.3.0.

**default:** `false`

## settings.plotSettings
`object`

Object to specify the appearance of the plots embedded in the table rows

### plotSettings.h
`number`

Height of the plot svg in pixels 

**default:** `15`

### plotSettings.w
`number`

Width of the plot svg in pixels 

**default:** `200`

### plotSettings.r
`number`

Radius of the plotted points in pixels 

**default:** `7`

### plotSettings.margin
`object`

Object specifying the dot plot margins

**default:** `{'left':40, 'right':40}`

### plotSettings.diffMargin
`object`

Object specifying the margins for the difference diamonds plot

**default:** `{'left':5, 'right':5}`

## settings.validation
`boolean`

Adds a link to download the summarized data in a comma-separated format, which exports a file named "`settings.variables.major`-`settings.variables.minor`-[current value of Summarize by control].csv"

**default:**  `false`