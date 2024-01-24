## Focus
* Creating the HTML for the pop-up
* Researching solutions to implement our features

## Investigate what we need to do
In week 3 we were searching some things for coding on internet, how we need to do it. We wanted to discover how we can change the mouse into a magnifying glass, how we can rotate the SVG with dragging and how the outgroups can be filtered out of the tree. We found some links that were useful, but we were still working on it.

* Link for changing the mouse into a magnifying glass: https://stackoverflow.com/questions/13171968/magnifying-glass-zoom-cursor-over-image
* Link for rotating the SVG with dragging: https://codepen.io/gox/pen/oNgrmpK
* Link for how to remove the outgroups out of the tree: https://stackoverflow.com/questions/73837022/toggle-class-and-remove-from-other-elements-using-a-filter + https://stackoverflow.com/questions/52105808/how-to-add-remove-objects-from-array-with-a-button-toggle

## Pop-up in HTML
We wanted to start with the pop-up in another component. We started with HTML and CSS to make it look like the design. 

```js
<!-- Popup.svelte -->

<script>
  let isOpen = false;

  function openPopup() {
    isOpen = true;
  }

  function closePopup() {
    isOpen = false;
  }
</script>

<button on:click={openPopup}>Open Pop-up</button>

{#if isOpen}
  <section class="popup">
    <div class="popup-content">
      <span class="close" on:click={closePopup}>&times;</span>
      <h2>Plant name <span>(R.Name)</span></h2>
      <ol>
        <li>Brassicaceae</li>
        <li>Brassicoideae</li>
        <li>Camelinodae (I)</li>
        <li>Boechereae</li>
        <li>Sandbergia</li>
        <li>whitedii</li>
      </ol>
      <div class="img-container">
        <img src="images/whitedii.jpg" alt="Whitedii" />
      </div>
      <div class="img-container">
        <img src="images/wereldkaart.jpg" alt="Wereldkaart" />
      </div>

      <ul>
        <li>Societal: N/A</li>
        <li>Geographic Area: S. British Columbia to N. Washington</li>
        <li>Dataset: Boechereae/Nik Hay</li>
      </ul>

    </div>
  </section>
{/if}
```

## Pop up result with little styling

![image](https://github.com/Juul03/BrassiToL/assets/118166691/48aa4302-39c3-45a2-9817-c01c2c8e813b)
