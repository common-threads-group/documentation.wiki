How to login to the server and connect to mongo.

### Server
* The server IP is: `165.227.76.52`
* The user is: `root`
* You will need the ssh keys that were posted in [slack](https://common-threads-group.slack.com)
* The command to login is: `ssh root@165.227.76.52 -i id_rsa`
    * Where `id_rsa` is the private key and is in your current directory
    * If you run into issues follow this [tutorial](https://unix.stackexchange.com/questions/257590/ssh-key-permissions-chmod-settings) _you may need to change the permissions of the keys_

### Mongo
* The server IP is: `165.227.76.52`
* Mongo is running behind port: `32768`
* _**Full Url**_: `mongodb://165.227.76.52:32768`
* It is running in a docker container
