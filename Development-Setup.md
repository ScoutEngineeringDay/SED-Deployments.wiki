This should be done by the command line of your choosing and more vagrant commands can be found on another wiki page.

1. Clone this repository into the folder you would like `git clone https://github.com/ScoutEngineeringDay/SED-Deployments.git`
2. Enter the new folder `cd SED-Deployments`
3. Check out the dev branch `git checkout dev`
4. Initialize all of the submodules `git submodule update --init --recursive`
5. Checkout dev branch for all the submodules `git submodule foreach git checkout dev`
6. Check if there are any missing updates to the submodules `git submodule foreach git pull` _(This may be unnecessary)_
7. Install Virtual Box https://www.virtualbox.org/wiki/Downloads
8. Install Vagrant https://www.vagrantup.com/
9. Start Vagrant `vagrant up`
10. When complete setup an rsync watcher for the Vagrant box `vagrant rsync-auto`
11. Website should now be on localhost:8080

Now you should have an instance of the website working on your computer that is pulling code live from the `/your_location_choice/SED-Deployments/SED-Web-Application` folder. 