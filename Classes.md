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

# Contact
Represents a contact from the sidebar.

## Methods
### getName
> Returns the name of the contact
```js
Contact.getName(): string
```

### getStatus
> Returns the status of the contact.
```js
Contact.getStatus(): string
```

### sendSnap
> Sends a snap to the contact with the number of snaps. Returns a boolean indicating its status.
```js
Contact.sendSnap(count: number): Promise<boolean>
```

### sendChat
> Sends a chat to the contact with the provided message. Returns a boolean indicating its status.
```js
Contact.sendChat(message: string): Promise<boolean>
```

### isGroup
> Returns a boolean indicating if the contact is a group.
```js
Contact.isGroup(): boolean
```

### isTeamSnapchat
> Returns a boolean indicating if the contact is Team Snapchat.
```js
Contact.isTeamSnapchat(): boolean
```

### isValid
> Returns a boolean indicating if the element is valid and if all methods will work. (Used internally)
```js
Contact.isValid(): boolean
```