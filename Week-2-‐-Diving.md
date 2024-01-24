## Focus
* Improve Phylogentic tree observable example
* Start filtering in the data
* Convert csv to json

## Improve Phylogenetic tree
The branches last week were not straight, as the observable tree did.  

## Data filtering
* Finding unique families in the tree
```js
// Variable to store the metaData of all the species
let metaData = [];
// Variable to store the uniqueFamilies
let uniqueFamilies = [];

// Fetch the metaData and store it in the variable
  const fetchJSONData = async () => {
    try {
      const response = await fetch("/data/metadataBrassiToL.json");
      if (response.ok) {
        const data = await response.json();
        metaData = data;
        findUniqueFamilies();
        console.log("unique", uniqueFamilies);
        filter();
        console.log(metaData);
      } else {
        console.error("Failed to fetch the data");
      }
    } catch (error) {
      console.error("Error fetching JSON data:", error);
    }
  };

// Fetch the data 
  onMount(async () => {
    fetchJSONData();
  });

// Find the uniqueFamilies and store them in the variable declared on top of the value
  const findUniqueFamilies = () => {
    const families = metaData.map((sample) => sample.FAMILY);
    uniqueFamilies = [...new Set(families)];
  };
```


## Endresult
**The phylogenetic tree plotted with the branches of the samples colored in the color of the tribes it belongs**
<img src="https://github.com/Juul03/BrassiToL/assets/118166691/ae23a812-9a38-4f2e-96cd-5cbc45c9a40d" alt="tree with colored branches" width="30%"/>

**The phylogenetic tree plotted with the text of the samples colored in the color of the tribes it belongs**
<img src="https://github.com/Juul03/BrassiToL/assets/118166691/9bcadb31-64ca-4bd9-ab5a-f371812df06e" alt="tree with colored supertribes" width="30%"/>

**The phylogenetic tree plotted with the uniqueFamilies as a filter**

<img src="https://github.com/Juul03/BrassiToL/assets/118166691/5aae3c8a-d403-4307-9b72-df19c29f328c" alt="tree with filter unique families" width="30%"/>

