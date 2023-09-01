# Intro

As we currently do not use a containerized solution, we need to release the code in the homolog and prod environment by sending the code using the rsync or git pull command.

This requires the user to have access permission on the servers to run the command.

# Setup

In this section, we will carry out the first configuration of the system.

In the /deployment directory, we have a github_server.service file you need to install it on the server in the /lib/systemd/system directory.

And run the commands for systemctl to activate the service.

You only need to set the user and the directory where the code was installed.

# Update

You just run git pull or rsync to update the code