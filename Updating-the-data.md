If we haven't updated the data yet, you can do so by running the update script.

This is assuming you followed the steps in [[Hosting quickstart]].

1. Enter the cloned repository
2. Run the update script
```sh
node ./app.js updateEdgeDL
```
3. Sync the new data
```sh
node ./app.js sync
```
4. Once finished, run the server
```sh
node ./app.js server
```

The server will begin collecting data for new versions/boards. This process may take up to an hour but usually takes 10 minutes because of how efficient it is.