# Vagrant
## Description:
Vagrant is an open-source software product for building and maintaining portable virtual software development environments.

## Setup:
1. Install VirtualBox https://www.virtualbox.org/wiki/Downloads
2. Install Vagrant https://www.vagrantup.com/downloads.html
**NOTE:** if VirtualBox hasn't been installed, Vagrant will give you an option to download an older version of Virtualbox which should be updated afterward.
3. Go to the desired directory with the Vagrantfile.
4. Run command `vagrant up --provision` and this will trigger Vagrant create you a virtualbox vm with the desired configurations and then provision the vm.
5. When the virtual machine is no longer necessary you can run `vagrant destroy` or `vagrant destroy -f` to remove the vm and everything within it from the host by regular means or by force.


## Commands:
### Start up VM
* `vagrant up` - Create a Vagrant virtual machine in current directory
* `vagrant up --provision` - Create a Vagrant virtual machine in the current directory and then trigger the provisioner.

### Destroy VM
* `vagrant destroy` - Destroy current directory vagrant virtual machine.
* `vagrant destroy -f` - Force destroy current directory Vagrant virtual machine.

### Connect to Vagrant VM
* `vagrant ssh` - Perform ssh into current directory vagrant virtual machine.
* `vagrant ssh-config` - Display vagrant virtual machine ssh configuration.

### Check Vagrant VM status
* `vagrant global-status` - Display list of vagrant vms located on host.
* `vagrant global-status --prune` - Clear list of vagrant vm that has not been update after removed.

### Vagrant plugins
* `vagrant plugin install {name}` - Install Vagrant plugin {name}.
* `vagrant plugin list`- Display a list of the Vagrant plugins that has been installed on host.

## Vagrant plugins recommend:
* hostmanager (1.2.2)
* vagrant-hostsupdater (1.0.2)
* vagrant-share (1.1.8, system)
* vagrant-vbguest (0.14.2)