If a "vanilla" VM is set up with a single user (1000) that has root access then ignore the following

If a VM is set up with root-less Docker and no root access for the user, then ask your administrator to open port 9001

The root-less Docker container also means that the Rstudio container does not have write access.  The docker-compose deals with this using the command agrument.  Anything written to the /home directory in the rstudio container will be read only on the VM.  

