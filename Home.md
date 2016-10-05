# Overview
The AE Table is an interactive tool that allows users to dynamically query adverse event (AE) data in real time. Examples and additional documentation are available at the [Rho Graphics Site](http://graphics.rhoworld.com/tools/aeexplorer/ "Rho Graphics").

The AE Table is an open source project built using standard web technology and will run in any modern web browser. The displays created are all dynamically linked to raw adverse event data which allows the tool to work with data from any adverse event coding system. The charts are created using [D3](http://www.d3js.org "D3.js").

## Background
Adverse events are undesirable experiences associated with the use of a medical product in a patient. The traditional method of reporting AEs in clinical trials is to provide detailed listings of every adverse event reported in a study. Medical monitors are tasked with reviewing these listings to monitor patient safety and search for complications with investigational products. Studies with large participant enrollment, severe diseases, complex treatments, or long protocols can lead to thousands of AEs and dozens of pages of listings. This method is inefficient and poses the risk that that clinically-relevant signals will be obscured by the sheer volume of events reported.

## Features
The AE Table contains all of the information available in standard listings, but we apply interactive elements common in website design to give users the ability to search the data. The default view is a single-screen display of AEs grouped by the MedDRA System Organ Class. Dot plots portray the incidence in the different treatment groups. Users can interact with the display in real time to:
- view confidence intervals for between-group differences
- expand the dataset to show nested preferred terms
- drill down to participant-specific data
- search by term of interest
- filter according to causality and severity
- select events based on a minimum incidence threshold (e.g., AEs with prevalence >5%)

## How to Use
Like D3, AE Table can be used in modern browsers (IE9+, Chrome, Firefox, etc.) either in the global namespace:
```html
<!--include d3 first-->
<script type='text/javascript' src='http://d3js.org/d3.v3.min.js'></script>
<script type='text/javascript' src='aeTable.js'></script>
```

or with an AMD module loader like [Require.js](http://requirejs.org/):
```javascript
require.config({paths: {aeTable: "aeTable"}});

require(["aeTable"], function(aeTable) {
   console.log(aeTable);
});
```

## Making an AE Table
An AE Table is created with a call to `aeTable()`, a function that takes two arguments, an HTML element and a settings object:

```javascript
  //Initialize AE table with two arguments: an HTML element and a settings object.
    var aeTable = aeTable('body', settings);
```

The first argument, `'body'`, tells the function where to draw the AE Table. This is a simple CSS selector, so it may reference a DOM element name (like in this example) or target an id or class attribute, like `'#aeTable-wrapper`'.

The second argument is a JavaScript object which defines the input data as well as filters and display defaults. All of the possible configuration options are described [here](https://github.com/RhoInc/aeexplorer/wiki/Configuration).

Having called `aeTable()`, a data array is passed to the `init()` method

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

## Example
- [Basic Example with 3 groups](http://bl.ocks.org/samussiah/raw/90e524b9ef2fdf8214d491aaca4cd3b3/)