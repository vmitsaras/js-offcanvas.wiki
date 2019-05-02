You can control which element would be focused with the [data-focus].

```html
<aside class="js-offcanvas" id="off-canvas-left" role="complementary">
  <div class="c-offcanvas__inner o-box u-pos-relative" tabindex="-1" data-focus>
     ...
  </div>
</aside>

<aside class="js-offcanvas" id="off-canvas-left" role="complementary">
     <a>..</a>
     <a data-focus>..</a>
     <a>..</a>
</aside>
```
[Scrolls to the top of menu - fixed #24](https://github.com/vmitsaras/js-offcanvas/issues/24)