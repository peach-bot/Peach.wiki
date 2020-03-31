Peach uses Kubernetes to distribute load.

### Requirements
To host or develop Peach you will need:
* A Kubernetes cluster
* A PostgreSQL database*
* [A Discord bot application](https://discordapp.com/developers/applications)

*not required yet

### Running the containers
It is recommended to use [skaffold](https://github.com/GoogleContainerTools/skaffold) for building and deploying to the cluster. You will need to create some secrets to run the bot.

In a folder called `secrets` in the root of the repository create a file called `BOTTOKEN` in which you place the bot token of your Discord application and a file called `CLIENTID` with your app's client ID. Then run the script `scripts/createsecrets.sh` which will create the required secrets out of the files you provided.

For development you can then run `skaffold dev`. To deploy only once run `scripts/deploy.sh`.