# SnapchatMacros
Utility to interact with the snapchat web interface.

## Methods
### openCamera
> Opens the camera and returns a boolean indicating its status.
```js
SnapchatMacros.openCamera(): Promise<boolean>
```

### takeSnap
> takes a snap and returns a boolean indicating its status.
```js
SnapchatMacros.takeSnap(): Promise<boolean>
```

### sendTo
> Opens the send to dialog and returns a boolean indicating its status.
```js
SnapchatMacros.sendTo(): Promise<boolean>
```

### selectAll
> Selects users from the send to dialog returns a boolean indicating its status.
```js
SnapchatMacros.selectAll(nameList: string[], nameListType: SnapchatAutomation.NameListType): Promise<boolean>
```

### sendSnap
> Sends the snap a certain amount of times and returns a boolean indicating its status
```js
SnapchatMacros.sendSnap(count: number): Promise<boolean>
```
