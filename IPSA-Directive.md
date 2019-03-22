# Using IPSA as an AngularJS directive

## Overview

The spectrum renderer used in IPSA has been configured to be used as an AngularJS directive. Angular directives, [read more here](https://www.w3schools.com/angular/angular_directives.asp), allows a developer to extend Angular JavaScript functionality into HTML tags. In other words, you can integrate IPSA's interactive spectrum renderer into a custom website with a few easy steps. 

## Contents

- [Dependencies](#dependencies)

- [Specifying Peptide Modifications](#specifying-peptide-modifications)


## Instructions

### Dependencies
First, the following files need to be included in your web page.

* Javascript files

    `Angular.js` [Angular v1.6.5](https://raw.githubusercontent.com/coongroup/IPSA/master/support/js/external/angular.min.js)

    `d3.vs.min.js` [D3 version 3 codebase](https://raw.githubusercontent.com/coongroup/IPSA/master/support/js/external/d3.v3.min.js)
    `d3-ease.v1.min.js` [D3 transitions](https://raw.githubusercontent.com/coongroup/IPSA/master/support/js/external/d3-ease.v1.min.js)
    `d3-tip.js` [Tooltip behavior](https://raw.githubusercontent.com/coongroup/IPSA/master/support/js/external/d3-tip.js)
    `IPSA.js` [Spectrum Renderer](https://raw.githubusercontent.com/coongroup/IPSA/master/support/js/internal/IPSA.js)

* CSS files

    `PeptideAnnotator.css` [IPSA's custom styling](https://raw.githubusercontent.com/coongroup/IPSA/master/support/css/internal/PeptideAnnotator.css)
    `Inconsolata.css` [Style sheet for Inconsolata font](https://raw.githubusercontent.com/coongroup/IPSA/master/support/css/external/Inconsolata.css)
    `Open+Sans.css` [Style sheet for Open Sans font](https://raw.githubusercontent.com/coongroup/IPSA/master/support/css/external/Open+Sans.css.css)
    `Montserrat.css` [Style sheet for Montserrat font](https://raw.githubusercontent.com/coongroup/IPSA/master/support/css/external/Montserrat.css)


    
----
