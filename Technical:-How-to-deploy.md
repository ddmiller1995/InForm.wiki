# Deployment

This wiki page outlines how to deploy and configure our web service to a brand new web server, if ever the need arises.

Warning: This requires a technical proficiency with the Windows command line.

## Installing our web server

* Windows 10 Pro or later (Windows 10 Home will not suffice)
* Install Git [here](https://git-scm.com/downloads).
  * Clone our git repository into the C:\ drive
  * `cd C:\`
  * `git clone https://github.com/ddmiller1995/InForm.git`
* Install [Python 3.6 & pip](https://www.python.org/downloads/release/python-361/)
  * Install our project's Python dependencies globally
  * `cd C:\InForm\config`
  * `pip install -r requirements.txt`
* Install node & npm [here](https://nodejs.org/dist/v6.10.3/node-v6.10.3-x64.msi)
  * Install node dependencies globally with the versions in our package.json
  * `cd C:\InForm\src`
  * `npm install -g`
* Docker Community Edition
  * First, install Docker's [dependencies](https://docs.docker.com/docker-for-windows/install/#what-to-know-before-you-install)
    * Basically you need to enable Hyper-V and Virtualization in the BIOS.
    * Then configure Docker to use your C:\ drive as a shared drive
  * Then, download and install Docker from [here](https://store.docker.com/editions/community/docker-ce-desktop-windows)
* Compile the js bundle with webpack
  * `cd C:\InForm\src`
  * `npm run compile`
* Build and then run our webservice!
  * `cd C:\InForm`
  * `docker-compose build`
  * `docker-compose up -d`
  * Check it out at http://localhost (or the machine's IP)

## Configure the web server to auto restart on boot

We configured our docker containers to always restart, even on a reboot. However, this feature doesn't quite work automatically. A call to `docker-compose restart` is required from the project root folder in order for our web service to work after a reboot. 

To remedy this, we wrote a quick windows batch script that should be configured to run once on boot.

The script waits for docker to finish starting, and then it restarts our docker containers so they become usable.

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