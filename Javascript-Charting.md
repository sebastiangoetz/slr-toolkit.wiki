## Javascript Charting

Javascript charting was introduced as an alternative to the _BIRT Charting_ Framework.

A detailed information on the structure and data flow for the charts can be reviewed [here](https://github.com/sebastiangoetz/slr-toolkit/blob/master/doc/javascript-charting.pdf).

### Information on BIRT Charting

The _BIRT Charting_ is a Framework that is integrated into the eclipse ecosystem, however it is a little outdated and has limitations in configuration.
It is not under active development, there are updates for major issues and errors but no major new features are added.
The latest version was as part of a major release of eclipse that came out in [June 2018](https://projects.eclipse.org/projects/birt/releases/4.8.0).

### Vega.js

The alternative approach that was chosen is the javascript charting framework _vega.js_.
It allows creation and manipulation of charts, graphs, diagrams and similar visualisations with interactive parts.
The configuration of the chart is written in the **JSON** format and the data is processed from **csv** files.

The charts can be changed in multiple ways by changing the JSON, documentation on what can be changed and what configuration options are available, check out the [documentation](https://vega.github.io/vega/docs/).

#### Vega-lite.js

There is also a simplified version of the vega spec called _vega-lite_, be sure to refer to the documentation of the full spec.
Internally every _vega-lite_ chart is compiled into a _vega_ chart thus every feature of _vega-lite_ can be reproduced in _vega_, the compiled vega of a vega-lite chart can be seen in the [online-editor](https://vega.github.io/editor/#/examples/vega-lite/) in the lower left.

