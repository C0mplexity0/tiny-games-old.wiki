## gameReady() method

Returns whether or not the game has loaded all of the information it needs to (e.g. the currently connected devices & the save data). Your game shouldn't try to interact with Tiny Games while this is false.

### Example

```js
if (gameReady()) {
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
