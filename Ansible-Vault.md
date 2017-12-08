To encrypt your Ansible variables file, you should execute commands similar to those below:
```
#Create a new file to encrypt
cp ansible_playbooks/roles/sed/vars/dev.yml ansible_playbooks/roles/sed/vars/dev.vault.yml

#Edit the variables as needed
vim ansible_playbooks/roles/sed/vars/dev.vault.yml

#Do the encryption.
ansible-vault encyrpt ansible_playbooks/roles/sed/vars/dev.vault.yml
```
Enter a password and confirm it when prompted. Then store that password in a file named `ansible-vault.txt` in the root of the project directory. This will be used when those secrets need to be used for provisioning your server.