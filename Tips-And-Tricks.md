## Get the hang of git, branching, etc

[This resource page](https://try.github.io/) from github is helpful, but two of its links are particularly useful for learning:
* [Learn Git Branching](https://learngitbranching.js.org/) -- a javascript game to help you grasp branches, refs, commits, rebasing, etc.
* [Visualizing Git](http://git-school.github.io/visualizing-git/) -- a sandbox for tinkering with a fake git tree to better understand the above concepts.

## Set up an SSH-config file

- Are you tired of typing some crap like `ssh -i ~/.ssh/digital_ocean.pub root@123.456.789.123` every time you want to SSH into our server?
- Would you rather just type `ssh tji`?
- Well we have the solution for you!

Make an SSH config file. [Here is a good tutorial](https://nerderati.com/2011/03/17/simplify-your-life-with-an-ssh-config-file/), but the tl;dr is:

1. Open ~/.ssh/config (you may have to create an empty file first)
2. Paste this stuff there:
```
Host tji
 HostName 162.243.229.6
 User root
 PreferredAuthentications publickey
 IdentityFile ~/.ssh/id_rsa.pub

Host tji-staging
 HostName 159.203.72.39
 User root
 PreferredAuthentications publickey
 IdentityFile ~/.ssh/id_rsa.pub
```
  * Note 1: if our server IPs change, you'll have to edit this. It's current as of 2018-06-20.
  * Note 2: if necessary, change `id_rsa.pub` to whatever public key you're using for digitalocean


3. Voila!
```
$ ssh tji
Welcome to Ubuntu 16.04.1 LTS (GNU/Linux 4.4.0-38-generic x86_64)
...
```
