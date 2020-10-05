# APIs

## setWitsconfigInfo
`setWitsconfigInfo` is for setting WITs environment, It should be called before `start` function or `watch` function.

```webidl
// async
    void setWitsconfigInfo(WitsInfoData data)
    dictionary WitsInfoData {
        DOMString? width;
        DOMString deviceIp;
        DOMString hostIp;
        DOMString baseAppPath;
        boolean isDebugMode;
        DOMString profilePath;
    }
```

### code

```js
const wits = require('@tizentv/wits');

const data = {
    deviceIp: '123.123.123.123',
    hostIp: '456.456.456.456',
    isDebugMode: true,
    baseAppPath: 'e:/dev/tizenworkspace/export', //The application path which you want to live-reload.
    profilePath: 'e:/dev/Wits/resource/profiles.xml' //Profile path for packaging your application.
};

await wits.setWitsconfigInfo(data);
```

## start
`start` is a sequence for building and installing your application, connecting PC and Target TV, pushing files, supporting live-reload feature.

```webidl
// async
    void start()
```

### code

```js
const wits = require('@tizentv/wits');

const data = {
    deviceIp: '123.123.123.123',
    hostIp: '456.456.456.456',
    isDebugMode: true,
    baseAppPath: 'e:/dev/tizenworkspace/export', //The application path which you want to live-reload.
    profilePath: 'e:/dev/Wits/resource/profiles.xml' //Profile path for packaging your application.
};

await wits.setWitsconfigInfo(data);
await wits.start();
```

## watch
`watch` is a sequence for connecting PC and Target TV, pushing files, supporting live-reload feature. (Except for re-building and re-installing your application.)

```webidl
// async
    void watch()
```

### code

```js
const wits = require('@tizentv/wits');

const data = {
    deviceIp: '123.123.123.123',
    hostIp: '456.456.456.456',
    isDebugMode: true,
    baseAppPath: 'e:/dev/tizenworkspace/export', //The application path which you want to live-reload.
    profilePath: 'e:/dev/Wits/resource/profiles.xml' //Profile path for packaging your application.
};

await wits.setWitsconfigInfo(data);
await wits.watch();
```

## disconnect
`disconnect` is for disconnecting communications between PC and Target TV.

```webidl
// async
    void disconnect()
```

### code

```js
const wits = require('@tizentv/wits');
await wits.disconnect();
```