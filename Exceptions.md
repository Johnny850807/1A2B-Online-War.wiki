`GameCoreException` is the base exception, means all the exception below extends from it.

Below all the listed exception showing that the possible error will occur from each module :
> The exception will be throwed into all the callback method on...Error(Exception err)

Server : 

`GameIOException` : There was something goes wrong when initializing the socket.
`ConnectionTimedOutException` : Network problem, the socket cannot connect to the server.

UserSigningModule : 

`UserNameFormatException` : The required name from the signing in user is invalid.