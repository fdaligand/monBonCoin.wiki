# Code description
Define the main algo of the monBonCoin web extenstion

## Background script

From [Dev Mozilla](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Anatomy_of_a_WebExtension#Background_scripts) 
>Background scripts are loaded as soon as the extension is loaded and stay loaded until the extension is disabled or uninstalled. You can use any of the WebExtension APIs in the script, as long as you have requested the necessary permissions.

Use in this webExtension to give access to Browser Action, as hide of add it authorized only if dedicated button in browser toolbar has been cliked.
[Related Doc]()

```javascript
chrome.browserAction.onClicked.addListener(parsePage);
```
[browserAction.onClicked](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/browserAction/onClicked)
>Call `parsePage` when user click on the monBonCoin button on the browser toolbar. 
#### Hint 
`browserAction.onClicked` send a `tab` object ( [tabs.Tab](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/tabs/Tab) ) to the callback.

**Extract from parsPage()**
```javascript
chrome.tabs.sendMessage(tab.id,"button pressed");
```
Sends a single message to the content script(s) in the specified tab.

## Content script 
[Mozilla Doc](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_scripts)

### Tips and Tricks 

* [inject scripts programmatically](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/tabs/executeScript)