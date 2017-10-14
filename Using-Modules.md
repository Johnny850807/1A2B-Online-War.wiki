All modules support different functionalities but have same processes to setup and use, <br/>

The tutorial will cover only the `UserSigningModule` and the 'RoomListModule'.

> To get the instance:
```
CoreGameServer server = CoreGameServer.getInstance();
UserSigningModule signingModule = (UserSigningModule) server.getModule(ModuleName.SIGNING);
```

> Sign in with the user's name and wait for the response
```
String name = nameEd.getText().toString();
signingModule.signIn(name , new UserSigningModule.Callback() {
            @Override
            public void onSignInSuccessfully(@NonNull User user) {
                Intent intent = new Intent(this, RoomListActivity.class);
                intent.putExtra("user", user); // send the user data to the next activity
                startActivity(intent);
            }

            @Override
            public void onSignInFailed(@NonNull Exception err) throws UserNameFormatException {
                if (err instanceof UserNameFormatException)
                    Toast.makeText(MainActivity.this, "User's name not valid.", Toast.LENGTH_SHORT).show();
                /* handle all the possible exception */
            }
        });
```
---
And for the next module, **RoomListModule**, the difference from here is that you should manage the lifecycle of the callback reference.

Many of modules support `registerCallback(callback)` and  `unregisterCallback(callback)` methods,
you should invoke to register the callback within the `onResume()` lifecycle and unregister the callback within the `onStop()` lifecycle.

> Note that: If you do not unregister the callback reference when you've been to the next activity, the error might occur because the callback is still listening to the event but the activity is not visible.

Therefore you can start using the module for each functionality.

For example, To get the current online roomlist :

invoke `roomListModule.getGameRoomList()`, then when the roomlist prepared, it will be sended as a parameter into your callback method `onGetRoomList()`. You should do something relating to your UI when you've got the roomlist.

Something like this:

```
@Override
void onGetRoomList(List<GameRoom> gameRooms){
    this.gameRooms = gameRooms;
    MyAdapter adapter = new MyAdapter(gameRooms);
    gameListView.setAdapter(adapter);
}
```