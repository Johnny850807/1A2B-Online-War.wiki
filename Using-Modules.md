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

Many of modules support registerCallback(callback) and  unregisterCallback(callback) methods,
you should invoke to register the callback within the onResume() lifecycle and unregister the callback within the onStop() lifecycle.