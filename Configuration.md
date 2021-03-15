#### Server

The server is the server the Minecraft client should connect to, by default it will point to Hypixel's server so it can be left as-is if the plan is to use the app for Hypixel, if not then the `host` is the servers IP or hostname

#### Minecraft

The minecraft section includes a `username` and `password` option, if using a Mojang account these should be filled out with your Mojang username and password for the Minecraft account you plan on using, your Minecraft username is most likely the email it was created with. If using with a microsoft account change `accountType` to `microsoft`, `username` and `password` are not required and will be left blank as you will be directed to the [Microsoft Link page](https://www.microsoft.com/link).

#### Settings

`Timeout` is how long the bot will wait before attempting to rejoin the server upon a disconnect (in ms)