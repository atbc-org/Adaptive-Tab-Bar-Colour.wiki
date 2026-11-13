# Customising Colour Transitions

Firefox applies a default transition effect to tab bar colour changes.

## Instant Colour Updates

To disable transitions and allow colours to update instantaneously, add the following to `userChrome.css` (see [[How to Apply Custom CSS|How-to-Apply-Custom-CSS]]):

```css
:root {
	--ext-theme-background-transition: none !important;
	--inactive-window-transition: none !important;
}
```

## Smooth Colour Transitions

To enable smooth colour transitions across the browser toolbox, tabs, and URL bar, add the following to `userChrome.css` (thanks to [@Moarram](https://github.com/Moarram/)):

```css
body, findbar, #navigator-toolbox, #TabsToolbar, #nav-bar, #PersonalToolbar, #sidebar-box, .tab-background, .urlbar-background {
	transition:
		background-color 0.5s cubic-bezier(0, 0, 0, 1) !important,
		border-color 0.5s cubic-bezier(0, 0, 0, 1) !important,
		outline 0.5s cubic-bezier(0, 0, 0, 1) !important;
}
```

## Smooth Transitions in Sidebery

To enable smooth colour transitions in the Sidebery sidebar add-on, add the following to the Sidebery Style Editor (thanks to [@MaxHasBeenUsed](https://github.com/MaxHasBeenUsed/)):

```css
.Sidebar, .bottom-space {
	transition: background-color 0.5s cubic-bezier(0, 0, 0, 1) !important;
}
```
