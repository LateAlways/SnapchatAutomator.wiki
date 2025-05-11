# FriendRequest
Represents a friend request element that can be accepted or ignored.

## Methods
### getName
> Returns the name of the friend request.
```js
FriendRequest.getName(): string
```

### getUsername
> Returns the username of the friend request.
```js
FriendRequest.getUsername(): string
```

### accept
> Accepts the friend request and returns a boolean indicating its status
```js
FriendRequest.accept(): Promise<boolean>
```

### ignore
> Declines/Ignores the friend request and returns a boolean indicating its status.
```js
FriendRequest.ignore(): Promise<boolean>
```

### isValid
> Returns a boolean indicating if the element is valid and if all methods will work. (Used internally)
```js
FriendRequest.isValid(): boolean
```