Imagine the following:
 * Spending multiple hours positioning multiple concentric circles of varying z-indexes and diameters, at times moving them in chromeDevTools pixel by pixel
 * Refactoring code to handle unforeseen edge cases
 * Going through the struggle of configuring Webpack
 * Building and launching the app without any errors

I opened up the application in Chrome on my laptop and played with the game a bit just to make sure everything was working as it should on various sized devices. I then took out my iphone for further validation only to find out that none of the fancy styles were rendering when a player wins or loses against the bot - hours of CSS gone to waste.

<img src="https://i0.wp.com/www.throughthewoodstherapy.com/wp-content/uploads/2016/08/shutterstock_400718536-e1494629616829.jpg?fit=675%2C450&ssl=1" alt="frustration" width="50%" height="auto">

## Rabbit Hole #1 - Debugging Mobile Safari

I stared at my iphone in complete disbelief. I thought to myself "how the hell do I debug on an iphone? 😭😭". Fortunately some heavily Googling I found [How to debug on mobile Safari](https://www.kenst.com/2019/03/how-to-debug-problems-on-mobile-safari/) and [How to access webpack dev server from mobile Safari](https://egghead.io/lessons/javascript-access-webpack-dev-server-from-mobile-safari-on-an-iphone). Avoiding installing an emulator and such saved quite a bit of time. Additionally Safari's dev tools closely resembles that of Chrome, both in terms of functionality and user interface made debugging, making the experience somewhat enjoyable. In the end the root of the problem was the following error:

<img src="https://github.com/tomzacchia/rock-paper-scissors/blob/master/design/safari-dev-tool.png" alt="safari-error">

## Rabbit Hole #2 - Don't Blame Webpack

Based on the error above my initial thought was that mobile Safari does not support the ECMA-262 string method ``` .replaceAll() ``` (only the 2 latest versions of mobile Safari support .replaceAll, however IOS 3.2-13.3 still account for 5.3% of Global use). A quick search on StackedOverflow confirmed my suspicions, which led me down a fruitless rabbit hole. I wondered if I had misconfigured a setting in the webpack.config.js and the polyfill for the string method replaceAll was not being added to the build bundle. I furiously opened up tab after tab, searching everything related to babel and webpack. "Babel specify target browsers", "Babel transpile ES6+ to ES5", "Webpack Babel", "Webpack build not working on mobile Safari" to name a few. Nothing was working, the same bug persisted with every build on the dev server. Finally I decided to replace .replaceAll with a regular expression as suggested by [CertainPerformance](https://stackoverflow.com/questions/60331988/javascript-replace-all-doesnt-work-in-safari-on-macos-ios). And just like that changing a little less than 10 characters of code fixed the bug.

```js
  "apple apple banana".replaceAll("apple", "banana"); // "banana banana banana"

  "apple apple banana".replace(/apple/gi, "banana"); // "banana banana banana"
```

<img src="https://cdn.ebaumsworld.com/thumbs/2012/08/27/080709/82726310/agent.jpg" alt="hysteria" />