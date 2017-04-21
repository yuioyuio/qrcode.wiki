Two issues I found while trying to follow a react course on pluralsight.

AVG will interfere with npm installing stuff on shared drive in vagrant

https://github.com/Medium/phantomjs/issues/19

vagrant and ubuntu does not support symlinks during npm install

https://github.com/npm/npm/issues/7308

actually, not supporting symlinks is an issue, it needs to be turned on for npm install to complete properly, I had issues running babel-node before doing this

https://github.com/npm/npm/issues/992

# Docker
Followed the instructions from https://docs.docker.com/engine/installation/linux/ubuntu/