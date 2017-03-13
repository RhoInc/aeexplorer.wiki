# Data Guidelines
AE Explorers are initialized using JSON data files that match the format created by [d3.csv()](https://github.com/mbostock/d3/wiki/CSV). The chart requires a data set with one record per adverse event with placeholder rows added for participants who didn't experience any adverse events over the course of the study. The chart uses column names from the AdAM data standard by default, but can be customized to work with any column names as long as the data structure is as expected. 

# Default Chart
The following columns data specification and settings are used to create an AE Explorer. A sample chart using this configuration is found [here](https://rhoinc.github.io/viz-library/examples/0008-safetyExplorer-default/ae-table/).

## Data Specification
| Settings Variable | Variable            | Default   | Required? |
|-------------------|---------------------|-----------|-----------|
| id                | Participant ID      | USUBJID   | Y         |
| major             | Major Category      | AEBODYSYS | Y         |
| minor             | Minor Category      | AEDECOD   | Y         |
| group             | Group Variable      | ARM       | Y         |

## Settings Object
No customization is needed to initialize a chart when the `data` object contains all default variables above. Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `aeTable("body",{}).init(data)`

# Customized Chart with Queries
The following data specs and chart settings can be used to create a chart with several custom filters, including Sex, Race and Query Status. A sample chart using this configuration is found [here](https://rhoinc.github.io/viz-library/examples/0011-safetyExplorer-queries/ae-table/).

## Data Specification
| Settings Variable | Variable            | Default   | Required? |
|-------------------|---------------------|-----------|-----------|
| id                | Participant ID      | USUBJID   | Y         |
| major             | Major Category      | AEBODYSYS | Y         |
| minor             | Minor Category      | AEDECOD   | Y         |
| group             | Group Variable      | ARM       | Y         |
| filter            | AE Seriousness      | AESER     | Y         |
| filter            | AE Severity         | AESEV     | Y         |
| filter            | AE Relationship     | AEREL     | Y         |
| filter            | AE Outcome          | AEOUT     | Y         |
| filter            | Site ID             | SITEID    | Y         |
| filter            | Treatment Arm       | ARM       | Y         |
| filter            | Sex                 | SEX       | Y         |
| filter            | Race                | RACE      | Y         |
| filter            | Query Flag ("Y" for yes) | QUERYFL   | Y         |

## Settings Object
```
 const settings = {
        'variables': {
            'group': 'ARM',
            'filters': [
                { 'value_col': 'AESER', 'label': 'Serious?', 'type': 'event' }, 
                { 'value_col': 'AESEV', 'label': 'Severity','type': 'event' }, 
                { 'value_col': 'AEREL', 'label': 'Relationship','type': 'event' }, 
                { 'value_col': 'AEOUT','label': 'Outcome','type': 'event' }, 
                { 'value_col': 'SITEID', 'label': 'Site ID','type': 'participant' }, 
                { 'value_col': 'ARM', 'label': 'Arm','type': 'participant' },
                { 'value_col': 'SEX', 'label': 'Sex','type': 'participant' },
                { 'value_col': 'RACE', 'label': 'Race','type': 'participant' },
                { 'value_col': 'QUERYFL','label': 'Open Query?','type': 'event' }
            ]
        },
        'defaults': {
            'placeholderFlag': {'value_col': "AEBODSYS", 'values': [""] },
            'maxPrevalence': 10,
            'maxGroups': 7,
            'totalCol': true,
            'diffCol': true,
            'prefTerms': false 
        },
        'plotSettings': { 'h': 15,
            'w': 200,
            'margin': { 'left': 40, 'right': 40 },
            'diffMargin': { "left": 5, "right": 5 },
            'r': 7 }
        };
```