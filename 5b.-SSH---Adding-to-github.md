## Adding key to Github

Copy the SSH public key to your clipboard.

If your SSH public key file has a different name than the example code, modify the filename to match your current setup. When copying your key, don't add any newlines or whitespace.

    $ pbcopy < ~/.ssh/id_ed25519.pub
    # Copies the contents of the id_ed25519.pub file to your clipboard

>Tip: If pbcopy isn't working, you can locate the hidden .ssh folder, open the file in your favorite text editor, and copy it to your clipboard.

Open Github Account settings And follow the link for `SSH and GPG Keys` 

<img
src="https://github.com/shadow-the-wise/images/blob/master/config-images/ssh.png"
alt="drawing" height="250px" width="25%" align="center" /> 

Click the `new SSH Key` button and paste the contents of the key. 

<img
src="https://github.com/shadow-the-wise/images/blob/master/config-images/title-sshkey.png"
alt="drawing" height="250px" width="50%" align="center" /> 

In the "Title" field, add a descriptive label for the new key. For example, if you're using a personal laptop, you might call this key "Personal laptop". Name it something cool. And that's it. Git will no longer ask for credentials.