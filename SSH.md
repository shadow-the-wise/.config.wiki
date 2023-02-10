
## Create SSH directory:

    mkdir ~/.ssh

Move to created directory:

    cd ~/.ssh

To create a SSH key, type:

    ssh-keygen -t rsa -C "<TYPE-EMAIL>"

a message will be displayed:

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
To create config file:

touch ~/.ssh/config
Edit the file to configure domains for the keys:

nano ~/.ssh/config
for example, if three accounts were added, should look like this:

# github account
Host github.com
HostName github.com
PreferredAuthentications publickey
IdentityFile ~/.ssh/id_rsa_myaccount_github

# gitlab account
Host gitlab.com
HostName gitlab.com
PreferredAuthentications publickey
IdentityFile ~/.ssh/id_rsa_myaccount_gitlab

# gitlab company account
Host gitlab.my_company.com
HostName gitlab.my_company.com
PreferredAuthentications publickey
IdentityFile ~/.ssh/id_rsa_mycompanyaccount_gitlab
Save file and exit.

Using two accounts from the same server (website) [Optional]
A new host has to be created.

Create a new entry on the ~/.ssh/config file(example with Github):

Host other.github.com
HostName github.com
PreferredAuthentications publickey
IdentityFile ~/.ssh/id_rsa_otheraccount_github
where other.github.com is the alias for the host, although the server(HostName) is github.com. The IdentityFile option points to a (previously) created key file configured with the required account.

After this, a custom url can be used to clone the project.

git clone git@other.github.com:USER/REPOSITORY.git
where other.github.com is the previously created domain.

Configure SSH on Repository site
To configure ssh on each repository website:

Copy the content of the id_rsa_X.pub with xclip command(may not be installed) to the clipboard(where id_rsa_X.pub is the wanted key file):

xclip -sel clip < ~/.ssh/id_rsa_X.pub
(content also can also be manually copied from the *.pub file)

Paste the content on the repository site, check next section.

Configure SSH on Github
Go to https://github.com/.

Go to Profile Settings > SSH and GPG Keys > click on button New SSH Key.

On Title add a descriptive label, such as the hostname of the device…​

On the Key field past the clip content with the key.

Finally click on Add SSH key and after that the site ask for the user password.

Configure SSH on Gitlab
Go to https://gitlab.com/.

Go to Profile Settings > SSH Keys.

On the Key field past the clip content with the key.

On Title add a descriptive label, such as the hostname of the device…​

Finally click on Add key.