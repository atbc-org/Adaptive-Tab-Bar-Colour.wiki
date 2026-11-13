# How to Apply Custom CSS

To apply custom CSS (`userChrome.css`) in Firefox:

1. Open `about:config` in the address bar and press Enter.
2. Search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`.
3. Open `about:support` in the address bar.
4. Locate **Profile Directory** (or **Profile Folder**) and click the **Open Directory** (or **Open Folder**) button.
5. Create a new folder named `chrome` in your profile directory if it does not already exist.
6. Inside the `chrome` folder, create a text file named `userChrome.css`.
7. Paste your CSS rules into `userChrome.css` and save the file.
8. Restart Firefox.
