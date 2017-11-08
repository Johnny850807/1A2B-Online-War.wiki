`GameCoreException` is the base exception, means all the exception below extends from it.

Below all the listed exception showing that the possible error will occur from each module :
> The exception will be throwed into all the callback method on...Error(Exception err)

Server : 
> The Server exception will be throwed by all the operations relating to server request.

`GameIOException` : There was something goes wrong when initializing the socket.
`ConnectionTimedOutException` : Network problem, the socket cannot connect to the server.

### Module exception <br/>
Each module exception contains an **error code** (which inside brackets) on behalf of an exception backend developers should reference to.

UserSigningModule : 

`UserNameFormatException` (100) : The required name from the signing in user is invalid.<br/>
`RoomStateException` (101) : The room's name should be in the range(1~9). <br/>
`RoomStateException` (102) : The room should be hosted by a player.<br/>
`RoomStateException` (103) : The room should be given a game mode.<br/>
