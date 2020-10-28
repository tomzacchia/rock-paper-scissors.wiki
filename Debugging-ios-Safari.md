Imagine the following:
 * Spending multiple hours positioning multiple concentric circles of varying z-indexes and diameters, at times moving them in chromeDevTools pixel by pixel
 * Refactoring code to handle unforeseen edge cases
 * Going through the struggle of configuring Webpack
 * Building and launching the app without any errors

I opened up the URL in Chrome on my laptop and played with the game a bit just to make sure everything was working as it should on different sized devices. I then took out my iphone for further validation only to find out that none of the fancy styles were rendering when a player wins or loses against the bot.

<img src="https://i0.wp.com/www.throughthewoodstherapy.com/wp-content/uploads/2016/08/shutterstock_400718536-e1494629616829.jpg?fit=675%2C450&ssl=1" alt="frustration" width="50%" height="auto">

## Rabbit Hole #1
I stared at my iphone in complete disbelief. I thought to myself "how the hell do I debug on an iphone? 😭😭". Fortunately some heavily Googling I found [How to debug on mobile Safari](https://www.kenst.com/2019/03/how-to-debug-problems-on-mobile-safari/) and [How to access webpack dev server from mobile Safari](https://egghead.io/lessons/javascript-access-webpack-dev-server-from-mobile-safari-on-an-iphone). Avoiding installing an emulator and such saved quite a bit of time. Additionally Safari's dev tools closely resembles that of Chrome, both in terms of functionality and user interface made debugging, making the experience somewhat enjoyable. In the end the root of the problem was the following error:

<img src="https://github.com/tomzacchia/rock-paper-scissors/blob/master/design/safari-dev-tool.png" alt="safari-error">

## Rabbit Hole #2