This should be done by the command line of your choosing and more vagrant commands can be found on another wiki page.

1. Clone this repository into the folder you would like: `git clone https://github.com/ScoutEngineeringDay/SED-Deployments.git`
2. Enter the new folder: `cd SED-Deployments`
3. Check out the dev branch: `git checkout dev`
4. Install Virtual Box: https://www.virtualbox.org/wiki/Downloads
5. Install Vagrant: https://www.vagrantup.com/
6. Install Vagrant Virtualbox Guest Additions plugin: `vagrant plugin install vagrant-vbguest`
7. Install Ansible: http://docs.ansible.com/ansible/latest/intro_installation.html
8. Encrypt your Ansible variables as described in the wiki page on [Ansible Vault](https://github.com/ScoutEngineeringDay/SED-Deployments/wiki/Ansible-Vault)
9. Start Vagrant: `vagrant up`
11. Website should now be on localhost:8080

Now you should have an instance of the website working on your computer that is pulling code live from the `/your_location_choice/SED-Deployments/SED-Web-Application` folder. 