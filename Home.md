Playwright is a Node. js library to automate Chromium, Firefox, and WebKit with a single API. 

## Platform Support
* Supports cross browser testing with `Chrome & Edge` (chromium engine), `Safari` (Webkit), `firefox` & `Opera`
* Supports different operating systems like `Mac`, `Windows`
* Mobile simulation can also be done resizing the browser for `Android`, `iOs`
* Has multiple language bindings - Javascript, Java, Typescript, Python, C#
* Supports API testing and can manipulate the network calls

## Features
* It has `auto wait` capability so it waits for elements before performing the action.
* The `trace` feature captures `screenshots`, `video`, `reports`, `log` the details & `rerun` incase failures
* The `inspector` tool helps to debug the scripts line by line and see what's happening on the screen
* by manipulating network calls it helps in stubbing, mocking, bypassing the authentication
* CodeGen is available to record the test flow. 

## Striking Features
* The `browser state` can be transferred to another browser 
* Means copy the browser cookies, local storage from the current session then in next testcase inject those details.
* The autowait feature checks first if it is attached to the DOM, visible, stable, enabled, ready to receive the events 
* Then performs the action (e.g click) - https://playwright.dev/docs/actionability

## Limitations
* Playwright does not support legacy Microsoft Edge or IE11
* Doesn't support to test on real mobile devices

Ref - https://playwright.dev/