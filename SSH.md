
## Create SSH directory:

    mkdir ~/.ssh

Move to created directory:

    cd ~/.ssh

To create a SSH key, type:

    ssh-keygen -t rsa -C "<TYPE-EMAIL>"

A message will be displayed:

## Generating public/private rsa key pair

Enter file in which to save the key 

    (/home/USER/.ssh/id_rsa):

You should type something of the default name of the file to distinguish service, such as: `id_rsa_myaccount_github`, `id_rsa_myaccount_gitlab`, `id_rsa_mycompanyaccount_gitlab`.

After this step a passphrase is needed for security, which can be empty.

Repeat previous step for every required account.

To see if the keys were successful created:

    ls ~/.ssh

which it is going to print all key files, for example:

  id_rsa_myaccount_github         id_rsa_myaccount_gitlab.pub
  id_rsa_myaccount_github.pub     id_rsa_mycompanyaccount_gitlab
  id_rsa_myaccount_gitlab         id_rsa_mycompanyaccount_gitlab.pub

Creating config file for manage SSH keys
Create the config file:

    ~/.ssh/config

Edit the file to configure domains for the keys:

    vim ~/.ssh/config

for example, if three accounts were added, should look like this:

# github account
Host github.com
HostName github.com
PreferredAuthentications publickey
IdentityFile ~/.ssh/id_rsa_myaccount_github

