# Data Guidelines
AE Explorers are initialized using JSON data files that match the format created by [d3.csv()](https://github.com/mbostock/d3/wiki/CSV). The chart is configured to use the AdAM data standards by default, but can be customized to work with any data set contains one row per measure or interest, and includes the required columns shown specified below. 

# Data Specification for Default Chart
The following columns are expected in a data file used to create a safety histogram. All settings variables are specified in the `settings.variables` object.

| Settings Variable | Variable            | Description                                   | Default   | Required? |
|-------------------|---------------------|-----------------------------------------------|-----------|-----------|
| id                | Participant ID      | Unique participant identifier                 | USUBJID   | Y         |
| major             | Major Category      | Name of high-level row grouping               | AEBODYSYS | Y         |
| minor             | Minor Category      | Name of low-level row grouping                | AEDECOD   | Y         |
| group             | Group Variable      | Column grouping                               | ARM       | Y         |

No customization is needed to initialize a chart when the `data` object contains all default variables above. Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `aeTable("body",{}).init(data)`