Interacting with a GC typically goes like this:

1. Listen for the `appLaunched` event. It will be emitted with a single `appId` property.
2. Talk to the GC using <todo>
3. Receive messages from the GC using <todo>
4. Listen for the `appQuit` event. It will be emitted with a single `appId` property if `gamesPlayed` is called and the given app ID is not included (but it was in the previous `gamesPlayed` call).
    - `appQuit` will not be emitted if the client disconnects from Steam. Also listen for `disconnected` and `error` events.