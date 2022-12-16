# With Docker

## .env

In the .env file, change the `MOUNT_DIR` and `SECRETS_DIR` to wherever you want the volume to bind to in your host file system.
If you don't want it to bind to the host's file system, then modify the `docker-compose.yml` accordingly

Generate a random password for the database. Each credential.txt should just be just the credential in the file and nothing else.  
The files you create are located in the volume `'${SECRETS_DIR}/Database:/secrets'`.

-   `username.txt`
-   `password.txt`

You'll need these credentials for the java container later.

## Next steps

Head to
[Configuration](https://github.com/amp7368/AmbrosiaADD/wiki/Environment#configuration)
for steps on how to configure the Java Container
