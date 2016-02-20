## Find out the active tab

This must be run from a background script.
If you want to read the url, title or favicon of a tab, you must have the "tabs" permission in your manifest.json.

```javascript
chrome.tabs.query({active: true}, function(tabs) {
  var tab = tabs[0];
  if (tab) {
    // this is the active tab. You can use other chrome extension apis
    // here, such as:
    //  * showing the pageAction for this tab,
    //  * updating the state (active, muted, highlighted, pinned) of this tab
    //  * move this tab to a different place in the window
    //  * insert CSS or JavaScript into the tab
    //  See https://developer.chrome.com/extensions/tabs for more
  }
});
```

## Display text (badge) in the Browser Action Icon

This must be run from a background script.

```javascript
chrome.browserAction.setBadgeText({text: "Hello!"});
```