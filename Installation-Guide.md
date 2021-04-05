To get started, clone down the repository using:
```
git clone https://github.com/itsneyoa/fragrunning-bot.git
```

Next go into the `fragrunning-bot` folder.
```
cd fragrunning-bot
```

Then install all the dependencies using Yarn.
```
yarn --ignore-engines
```

While the dependencies are being installed you can copy the configuration file.
```
cp config.example.json config.json
```

Next edit and setup the config file as shown [here](https://github.com/itsneyoa/fragrunning-bot/wiki/Configuration):
```
nano config.json
```

Finally you can start the app!
```
node index.js
```
