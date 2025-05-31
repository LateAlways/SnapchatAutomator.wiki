# SnapchatAutomation
Wrapper for the whole snapchat web interface.

## Enums
### NameListType
> Represents the type of name list used in other methods.
```js
SnapchatAutomation.NameListType.WHITELIST
SnapchatAutomation.NameListType.BLACKLIST
```

## Methods
### getNewSnaps
> Returns a list of `Contact` from which you have unopened snaps.
```js
SnapchatAutomation.getNewSnaps(): Contact[]
```

### getNewChats
> Returns a list of `Contact` from which you have unopened chats.
```js
SnapchatAutomation.getNewChats(): Contact[]
```

### getContactsRead
> Returns a list of `Contact` from which you don't have unopened chats nor unopened snaps.
```js
SnapchatAutomation.getContactsRead(): Contact[]
```

### getContacts
> Returns a list of `Contact`
```js
SnapchatAutomation.getContacts(): Contact[]
```

### getFriendRequests
> Returns a list of `FriendRequest` or a boolean indicating its status on failure.
```js
SnapchatAutomation.getFriendRequests(): Promise<FriendRequest[] | boolean>
```

### closeAddFriends
> Closes the add friends dialog invalidating any `FriendRequest` object.
```js
SnapchatAutomation.closeAddFriends(): Promise<boolean>
```

### sendSnap
> Sends a snapchat to everyone on the name list based on the name list type and sends it a specified amount of times.
```js
SnapchatAutomation.sendSnap(nameList: string[], nameListType: SnapchatAutomation.NameListType, count: number): Promise<void>
```