# Adaptive Context Menus

To apply the adaptive theme to context menus and panels, add the following to `userChrome.css` (see [[How to Apply Custom CSS|How-to-Apply-Custom-CSS]]):

```css
:is(menupopup, panel):where(:not([type="arrow"])) {
	--panel-background-color: unset !important;
	--panel-border-color: unset !important;
}
```

On Linux, disable native context menus by opening `about:config` and setting `widget.gtk.native-context-menus` to `false`.
