* Install with npm: `npm install js-offcanvas`
* Install with yarn: `yarn add js-offcanvas`

## JS & CSS
Include the `.css` and `.js` files in your site.
```html
<script src="js-offcanvas.pkgd.min.js"></script>
<link href="js-offcanvas.css" rel="stylesheet">
```
## HTML
```html
    <div class="c-offcanvas-content-wrap">
        <a href="#offCanvas" id="triggerButton">Menu</a>
         <!-- Your Main Content goes here -->
    </div>
    
    <aside id="offCanvas"></aside>
```
## Initialize
- [Initialize with JS](https://github.com/vmitsaras/js-offcanvas/wiki/01-Getting-Started#initialize-with-js)
- [Initialize with html](https://github.com/vmitsaras/js-offcanvas/wiki/01-Getting-Started#initialize-with-html)

### Initialize with JS
```js

$('#offCanvas').offcanvas({
    modifiers: 'left, overlay', // default options
    triggerButton: '#triggerButton' // btn to open offcanvas
});
```

### Initialize with HTML
```html
<a  class="js-offcanvas-trigger" 
    data-offcanvas-trigger="off-canvas-id"
    href="#off-canvas">Menu</a>

<aside class="js-offcanvas" 
       data-offcanvas-options='{"modifiers": "left,overlay"}' 
       id="off-canvas-id">...</aside>
```

```js   
  // Trigger Enhance
   $( function(){
       $(document).trigger("enhance");
   });
   ```