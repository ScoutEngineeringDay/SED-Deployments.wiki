# Editing files in Vagrant using your local copy of Atom

In case you want to have an IDE locally, but have your Development environment be on a VM

1. Install Atom on your local (host) machine: https://atom.io/
2. Install the "remote-sync" package: https://atom.io/packages/remote-sync
3. Ensure Vagrant is running (e.g. `vagrant up`)
4. Create an empty directory on your local (host) machine that you want to "sync" with a directory on the Vagrant VM
5. Open that empty directory in Atom
6. Right click on it, select "Remote Sync -> Configure"
7. Fill in the SSH configuration details
    * Hint, run `vagrant ssh-config` to get these details for a Vagrant VM
    * You can test them by trying: `ssh -p [port] -i [identityfile] [user]@[hostname]`
    * For the remote folder, you can use a relative path (based on user's home directory)
8. Right click on the empty folder again, select "Remote Sync -> Download Folder". Wait while it syncs your remote folder down to the host.
9. Edit the files. If you have it upload on save (see configuration of "remote-sync"), then saving will upload the changes to Vagrant.
    * Otherwise, you can "Remote Sync -> Upload File" by right clicking on the individual file
    * You can also "Monitor File" for remote changes (to sync down to your local machine when changed remotely)