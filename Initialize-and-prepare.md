First, all of your activities dealing with the game logics should extend to `GameActivity` which helps you to manage some lifecycles.

---

You should launch up the game servers **at the beginning line at the `onCreate()` method of your own overriding `Application`**.

Make sure that all the modules and the networks work well, otherwise the functionalities won't be supported at all.

---

`CoreGameServer` is a singleton which a facade supporting all the modules you need, you should launch it first,
using `CoreGameServer.getInstance()` to get the instance object of it.

**Launch the server**:

Use `startEngine(Context context)`, and simply pass the `Context` instance as an argument. 
>This will start up a `Service` to hold up the socket infrastructure and prepare modules needed.

**Get the module**:

The core partitions all the functionalities into each module,
For example, if you want a **sign-in** functionality-set, you need a **UserSigningModule**,
if you want to show a room list, then you need a **RoomListModule**.
Use `getModule(ModuleName name)`, and pass the module name which an **enum**.

>for example, to get the signing module which supports user sign in function:
```
CoreGameServer server = CoreGameServer.getInstance();
UserSigningModule signingModule = (UserSigningModule) server.getModule(ModuleName.SIGNING);

/* then you can start using module to do what you need */
```

---

For all modules mapping, we provide a table for you:

**(Module name)**   **(Module base class name)**

SIGNING  UserSigningModule
ROOMLIST  RoomListModule