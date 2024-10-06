This is a simple guide on what each file means in the game template.

## game.json
This is the main config file for your game. More info [here](Configuring-game.json).

## data.json
This file may appear once you've run your game and contains any save data you have.

## app directory
Whenever Tiny Games refers to the "app" it's talking about the downloadable software which hosts games for people to play. The app directory contains all of your code for the app.

## web directory
Whenever Tiny Games refers to the "web" it's talking about any pages which appear when you connect a device to the app. These are always web pages and always run through the browser. The web directory contains all of your code for the web.

## index.html
Both the app and web directories have index.html files. These are the pages you should build your site from.

## tiny-games.app.mjs
This is the app API which allows your app code to interact properly with Tiny Games. You can import this script like so:
```js
import tinyGames from "/tiny-games/scripts/games/tiny-games.app.mjs";
```

Full documentation for the App API script can be seen [here](The-App-API-Script).

## tiny-games.web.mjs
This is the web API which allows any connected devices to interact properly with the app. You can import this script like so:
```js
import tinyGames from "/tiny-games/scripts/games/tiny-games.web.mjs";
```