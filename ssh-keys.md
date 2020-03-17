Git is built to use ssh to communicate with the remote git server. To properly use ssh with git you will need to generate ssh keys.

I'm including commands here that work on Linux because I'm not as familiar with the process under Windows or Macintosh. Mac will probably be very similar to Linux. Windows may also be similar if you install the windows git client and use the git bash command line.

Use the linux command ssh-keygen to generate an ssh key pair.

```bash

$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/user_name/.ssh/id_rsa): /home/user_name/.ssh/other_id_rsa
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/user_name/.ssh/id_rsa
Your public key has been saved in /home/user_name/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:UxlZ1lRQy7kF/KVfDR2tY5pnxesvQmAleGHHBAdBSGA user_name@svartalfheim
The key's randomart image is:
+---[RSA 3072]----+
|      Eo.+OX*++*=|
|     .  o.+*o =.*|
|         .oo   X+|
|         .o   = O|
|        S. . + =o|
|         .  + o..|
|           . o.  |
|            . .. |
|             . .o|
+----[SHA256]-----+
```
This isn't my real ssh key, so no secrets given away here. The ssh-keygen command generated two files, id_rsa and id_rsa.pub and stored them in /home/user_name/.ssh/

The file id_rsa is a private key and should be kept secret. It is locked with the passphrase you typed during generation, but if someone had that file and was able to brute force your passphrase they could pretend to be you to any server that is configured to accept your ssh key for authentication.

The file id_rsa.pub is the public half of the key pair and we're going to give github a copy of that. Open it in a text editor or display it in the terminal and copy the contents to your clipboard. It should look like this:

```bash
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDAKil6vCdNWpKea52ONIm480kK8ApgC3ZwG0ffEfPyyXYnfN+9l3KViiGSljE42By8KOm6Yl22EZpkqTAeXtkCPTHY+j1D4uUz2JJUPfAvOF2UbR5ijPsTOqhLLDITwKFSylkONMYpMyk8SBm6g/r/nALqkb2ke7QyKMc5wKbsXRRKREd4RcGUFPux/Hz82i82O8t3dooVU80Hc+8bZoS2iYfOsozqoY3QbdWYbsoyS1o4Qv3FAAq8CQ2o7UcnvkabkIodWmF2tkA9zZRIw7qHSp8hWB+nVlleUY/XGUMytDw+Ay+0teokK+sjPtZR81L84/2bLBNtV5ng78ukPuvX60Rj7ozqMV/1AbLiNbKmfz1ox8urHlt9WSyE+0nVvb8TEIJcEJMYJ2Pz6bRf/KFdrIYEqlLCGQTWRPnSh4L/Zep9tNbQgKrMd0la4fZWHf2pKezK23ak8xbCjxfRTObp2AXsYBN4hQNnUnjtQgxTT9mDzlSV/VAufrnYtINCDG8= user_name@svartalfheim
```

Now browse to your github settings page and select SSH and GPG keys. [https://github.com/settings/keys](https://github.com/settings/keys). Click the New SSH key button in green on the right and paste the public key into the Key field. You can give the key a friendly title in the title box. Make sure you're pasting the contents of id_rsa.pub and not the private key from id_rsa. The private key will start with a line that says `-----BEGIN OPENSSH PRIVATE KEY-----`. When you're done click 'Add SSH key'.

ToDo: Windows and Macintosh specific instructions.
