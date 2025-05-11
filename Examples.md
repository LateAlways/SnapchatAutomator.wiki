# Examples
Here are a few examples of scripts.

## Add all back
> This script gets the friend request list, add backs everyone and closes the dialog.
```js
let friendRequests = await SnapchatAutomation.getFriendRequests(); // FriendRequest[]
for(const friendRequest of friendRequests) {
    await friendRequest.accept();
}
await SnapchatAutomation.closeAddFriends();
```

## Send a message to all contacts
> This script gets all contacts and sends a chat with "Hello World!" to each of them.
```js
let contacts = await SnapchatAutomation.getContacts(); // Contact[]
for(const contact of contacts) {
    await contact.sendChat("Hello World!");
}
```

## Send 10 snaps to all
> Sends 10 snaps to everyone
```js
await SnapchatAutomation.sendSnap([], SnapchatAutomation.NameListType.BLACKLIST, 10);
```

## Send 3 snaps to all but John
> Send 3 snaps to all but contacts except for any named "John"
```js
await SnapchatAutomation.sendSnap(["John"], SnapchatAutomation.NameListType.BLACKLIST, 3);
```

## Send a snap individually
> Sends a snap individually to all contacts.
```js
let contacts = await SnapchatAutomation.getContacts(); // Contact[]
for(const contact of contacts) {
    await contact.sendSnap(1);
}
```
