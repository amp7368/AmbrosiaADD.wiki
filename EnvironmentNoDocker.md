# Without Docker

## mysql

[Install mysql](https://dev.mysql.com/downloads/installer/) to create a `server`
Afterward installation, create a new database. You can set up connect to your local server and create new Database with the Mysql Workbench. Add a user for the bot if you want. The bot needs the following information for a connection to the created database:

-   `username`  
    The username to connect with. Default is `root` I believe
-   `password`  
    The password to connect with.
-   `host`  
    The host of the machine the server is run on. If you're running the bot on the same machine, `localhost` should work.
-   `port`  
    Default is `3306`
-   `database`  
    The name of the database within the server. Each server can have multiple databases.

## Run the jar

The jar needs to be executed with the java 17+ runtime environment. If you were able to build, but can't execute make sure your [JAVA_HOME](https://www.geeksforgeeks.org/how-to-set-java-path-in-windows-and-linux/) and/or Path is set correctly

Navigate to the folder `${botsBuildDir}/ambrosia` and run the jar with `java -jar "./AmbrosiaADD-1.0-SNAPSHOT-all.jar"` Replace 1.0 with the current version.

I made a file called `start.bat` to run the command without having to open command prompt.

```bat
java -jar "./AmbrosiaADD-1.0-SNAPSHOT-all.jar" -o true
@pause
```

This should ask you to configure the generated database config

## Database Connection

Fill in the appropriate fields for the database connection in the generated `./Database/Config/Database.config.json`.  
Then change `isConfigured` to `true`, and `DROP_THE_DATABASE_AND_RECREATE` to `true`  
Then run the bot again. Again it should fail, but with a different warning

## Discord Bot

Fill in the appropriate fields for the discord bot in the generated `./Discord/Config/Discord.config.json`. Refer to [Developer Portal](https://discord.com/developers/applications) for your Bot token.

Fill in the appropritate fields in `./Discord/Config/Permissions.config.json` as well.

# Finishing up

You should be able to run the bot now! Remember to change `DROP_THE_DATABASE_AND_RECREATE` back to `false`
