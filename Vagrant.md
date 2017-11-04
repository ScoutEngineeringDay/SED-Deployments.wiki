# Vagrant

Setup:
1. Install VirtualBox https://www.virtualbox.org/wiki/Downloads
2. Install Vagrant https://www.vagrantup.com/downloads.html
3. Run command `vagrant init hashicorp/precise32`
   * NOTE: The `hashicorp/precise32` creates a definition of the box
4. Run command `vagrant up --provision`

Commands:
* vagrant up
* vagrant up --provision
* vagrant destroy
* vagrant destroy -f
* vagrant ssh
* vagrant global-status
* vagrant global-status --prune
* vagrant plugin install {name}
* vagrant plugin list
* `vagrant rsync-auto` Will initilize the shared folder sync.

vagrant plugins recommend:
* hostmanager (1.2.2)
* vagrant-hostsupdater (1.0.2)
* vagrant-share (1.1.8, system)
* vagrant-vbguest (0.14.2)