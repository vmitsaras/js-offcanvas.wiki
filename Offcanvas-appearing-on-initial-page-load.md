```html
<aside class='js-offcanvas' id='...' hidden>
```
```js
$( document ).on( "create.offcanvas", function( event ){
       $( event.target ).removeAttr('hidden');
});
```
[Offcanvas appearing on initial page load #11](https://github.com/vmitsaras/js-offcanvas/issues/11)