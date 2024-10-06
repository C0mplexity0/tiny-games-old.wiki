## Importing the script
You can use the following code to import the App API script:

```js
import tinyGames from "/tiny-games/scripts/games/tiny-games.app.mjs";
```

This will allow your game to properly communicate with the app.


## gameReady() method

Returns whether or not the game has loaded all of the information it needs to (e.g. the currently connected devices & the save data). Your game shouldn't try to interact with Tiny Games while this is false.

### Example

```js
if (tinyGames.gameReady()) {
  // Start the game
}
```

### Parameters

None.

### Return value (boolean)

Whether the game is ready yet or not.


## gameReady event

Fires once gameReady() is set to true (see above).

### Example

```js
window.addEventListener("gameReady", () => {
  // Start the game
});
```

### Event properties

None.


## gameExiting event

Fires before the game closes. Any save data that hasn't been set yet should be set when this event fires, and anything else that needs to happen before the game closes should happen too.

### Example

```js
window.addEventListener("gameExiting", () => {
  tinyGames.setData("lastExitTime", Date.now());
});
```

### Event properties

None.


## AppDevice class

An AppDevice is a device which is connected to the app.

### Instance properties

#### username (string)
The username the user entered when connecting.

#### id (string)
The unique id of the device.

#### connected (boolean)
Whether or not the user is connected to the app. (The connection between their device and the app may sometimes disconnect and reconnect).

#### latency (number)
The latency in milliseconds of the connection between the device and the app.

#### lastPong (number)
The last time the device responded to a ping from the app.

### Instance methods

#### remove()
Disconnects the device from the app entirely. If it is the last device connected, the game will stop and the app will return to the Add Device screen.

Parameters:
None.

Return value:
None.


## getDevices() method

Returns an array of the currently connected AppDevices (see above).

### Parameters

None.

### Return value (AppDevice[])

All of the currently connected AppDevices.


## emitToDevice() method

Emits a message to a specified device.

### Example

```js
if (tinyGames.gameReady()) {
  tinyGames.emitToDevice(device, "setLevel", 1);
}
```

### Parameters

device: AppDevice - The device to emit to.

event: string - The event to emit.

...data: any[] - Any extra information to include.

### Return value

None.


## emitToAllDevices() method

Emits a message to all connected devices.

### Example

```js
if (tinyGames.gameReady()) {
  tinyGames.emitToAllDevices("setLevel", 1);
}
```

### Parameters

event: string - The event to emit.

...data: any[] - Any extra information to include.

### Return value

None.


## getData() method

Gets the specified save data.

### Example

```js
window.addEventListener("gameReady", () => {
  const playerAchievements = tinyGames.getData("playerAchievements");
});
```

### Parameters

key: string - The key for the save data that you want to access.

### Return value (any)

The save data that you requested.


## setData() method

Sets a value in the game's save data. This value will be saved in a file automatically, ready for the next time your game is played.

### Example

```js
tinyGames.setData("highScore", 30);
```

### Parameters

key: string - The key of the value you want to set.
value: any - The value you want to set.