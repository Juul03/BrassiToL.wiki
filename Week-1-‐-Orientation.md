## Focus 
* Checked the format of the given data sources 
* Exploring possibilities of plotting a phylogenetic tree
* Putting the data in the right format (csv to json)

## Searching possible solutions with d3.js
* [observable d3 - phylogenetic tree](https://observablehq.com/@d3/tree-of-life)

## Searching possible solutions to plot the three with npm packages
* Phylocanvas [https://codepen.io/Juul03/pen/QWYRMOa](https://codepen.io/Juul03/pen/QWYRMOa)
* Phylotree
* Treelib

Did not work, later found out that it partly had to do with the modified file we were working with, but also that the "window" property could not be accessed in sveltekit.

## Trying to plot the tree
**→**  *Jeej! De eerste plot is er. Maar wel een beetje wonky lijntjes en gekke fill.*

<img src ="https://github.com/Juul03/BrassiToL/assets/116149324/cb01435f-3c85-4151-8588-bfec99129855" alt="" width="40%" />

***→**  Zo! Rechte lijnen, maar nog niet in een hoek van 90 graden én ook nog geen middelpunt…*

<img src="https://github.com/Juul03/BrassiToL/assets/116149324/d5b58441-34dc-49f4-bafc-4c4d54d45f6f" alt="" width="40%" />

***→**  Proberen om de lijnen recht te krijgen in een hoek, was nog geen succes…*

<img src="https://github.com/Juul03/BrassiToL/assets/116149324/6ce09280-bf77-498a-ae47-910d312bc758" alt="" width="40%" />

We found out at the end of the week that we had so much trouble with plotting the tree because the newick file did not work because the file was adapted

