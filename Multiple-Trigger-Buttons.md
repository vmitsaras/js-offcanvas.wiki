## Method A
``` html
<button data-offcanvas-trigger="left">js-trigger-offcanvas</button>
<button data-offcanvas-trigger="left">js-trigger-offcanvas</button>

<aside class="js-offcanvas" data-offcanvas-options='{"modifiers":"left, overlay"}'  id="left">
...
</aside>
```
``` js
$( document ).trigger( "enhance" );
```

## Method B
``` html
<button class="js-btns">js-trigger-offcanvas</button>
<button class="js-btns">js-trigger-offcanvas</button>

<aside id="left">...</aside>
```
``` js
$( '.js-btns' ).offcanvasTrigger( {
  offcanvas: "left"
});
$( document ).trigger( "enhance" );
```

Issue: [Support for multiple trigger buttons #42](https://github.com/vmitsaras/js-offcanvas/issues/42)