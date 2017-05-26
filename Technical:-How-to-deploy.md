#Deployment

## Installing our web server

* Windows 10 Pro or later (Windows 10 Home will not suffice)
* Python 3.6
* Node & NPM
  * Install Webpack globally with the version in our package.json
* Docker Community Edition
  * First, install Docker's [dependencies](https://docs.docker.com/docker-for-windows/install/#what-to-know-before-you-install)
  * Then, download and install Docker from [here](https://store.docker.com/editions/community/docker-ce-desktop-windows)

## Configure the web server to auto restart on boot

1. Open up the run window (Window key + R)
1. Type "shell:startup" and press enter. Your file explorer should show up with a path like (C:\Users\luisn\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup)
1. Place inform.bat from the docker folder in our repo into the folder that popped up.
1. Edit inform.bat so that it cd's into the project root directory (the one above src)
1. Make sure to run "docker-compose build" in our project root so we can eliminate that as a possibility in case something goes wrong.
1. Also run “npm run compile” from the src dir for the same reason as the previous step
1. Run "docker-compose up -d"
1. Reboot your computer
1. When your computer restarts, you should see a command prompt pop up with some nice and ugly python tracebacks. This is the script perpetually trying to run "docker-compose ps" to determine when docker is up and running on your machine. Eventually, it should say "RESTARTING DOCKER" and then it should automatically restart the docker containers. It will then say "press enter to exit" (we are keeping this in for now so we can read error messages if they happen for now. We can remove it when we deploy.)
1. If anything didn’t happen as expected, please let me know. You should be able to access the page at http://localhost:80


## Installing our backup and restore tool

Download our installer from the master branch in our Github repo.