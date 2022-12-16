There are two ways to run the bot.

Both require you to complete the steps on this page

-   #### Without Docker
    Build the project, set up a mysql database, and `java -jar jarfilehere`
-   #### With Docker
    Build the project, change the .env variables, and `docker compose up`

# Set up Local Environment

## Requirements

-   [gradle](https://gradle.org/install/)
-   [java-jdk:17+](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
-   an empty or new [mysql-database](https://dev.mysql.com/downloads/installer/)
-   a discord-bot token from your [Developer Portal](https://discord.com/developers/applications)
-   A text editor. I use [IntelliJ](https://www.jetbrains.com/idea/download/)

I'll skip a tutorial on how to install gradle, java, and the text editor.

# Build

## Cloning

Clone the [repository](https://github.com/amp7368/AmbrosiaADD) from Github. The master branch should always be in a functional state.
Ask to be invited so you can push commits to the repository

## Gradle sync

From here, you can refresh gradle to sync the dependencies.

## gradle.properties

In the `./gradle.properties` file, set the `botsBuildDir=` to the (possibly absolute) path location you want the shadowJar to build to. The folder `${botsBuildDir}/ambrosia` will hold the generated configuration files later. Note that you can also set this variable in [gradle.properties in GRADLE_USER_HOME](https://docs.gradle.org/current/userguide/build_environment.html)

## shadowJar

Run the `gradle shadowJar` task. It will build in the `./build` directory, and copy to `${botsBuildDir}/ambrosia` if you have it set.

# Next steps

Head over to one of the following depending on how you plan to run the bot

## [Without Docker](https://github.com/amp7368/AmbrosiaADD/wiki/EnvironmentNoDocker)

## [With Docker](https://github.com/amp7368/AmbrosiaADD/wiki/EnvironmentDocker)
