Two issues I found while trying to follow a react course on pluralsight.

AVG will interfere with npm installing stuff on shared drive in vagrant

https://github.com/Medium/phantomjs/issues/19

vagrant and ubuntu does not support symlinks during npm install

https://github.com/npm/npm/issues/7308

actually, not supporting symlinks is an issue, it needs to be turned on for npm install to complete properly, I had issues running babel-node before doing this

https://github.com/npm/npm/issues/992

# Docker

Followed the instructions from https://docs.docker.com/engine/installation/linux/ubuntu/

# Mongo Container

Start a mongoDB container

https://hub.docker.com/_/mongo/

Use this command if you want to connect Robomongo from outside the VM

`docker run -p 27017:27017 --name mongo_instance_001 -d mongo`

Start an mongoDB admin console container, allows you to create collections and documents

https://hub.docker.com/_/mongo-express/

Mapped ports in my VagrantFile

    config.vm.network "forwarded_port", guest: 27017, host: 27017
    config.vm.network "forwarded_port", guest: 8081, host: 8081

# Robomongo

Unsure how to connect robomongo to the mongo container running inside the vagrant VM, I think an SSH tunnel needs to be set up. It may be possible just to have a SSH tunnel container that does the heavy lifting.

Potential ideas

- https://github.com/kingsquare/docker-tunnel
- http://stackoverflow.com/questions/35720529/connect-robomongo-to-mongodb-docker-container
- https://docs.docker.com/engine/examples/running_ssh_service/
- https://docs.docker.com/engine/examples/mongodb/