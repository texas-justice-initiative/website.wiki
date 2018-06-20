We have bare git repos with git hooks on our staging and production servers to facilitate deployment. Have a look at [this guide](https://gist.github.com/noelboss/3fe13927025b89757f8fb12e9066f2fa) for an idea of how it's set up.

### 1. Run and test your changes [locally](DevelopingLocally)

### 2. Make sure your public SSH key is stored on the server
Hit up `#development` in Slack if you don't.

### 3. Set up the appropriate git remotes
```
git remote add prod user@ip.of.our.prod.server/website.git
git remote add staging user@ip.of.our.staging.server:git/website.git
```
- Pro tip: skip all the root@ip nonsense, and set up an [SSH config file](https://github.com/texas-justice-initiative/website/wiki/Tips-And-Tricks#set-up-an-ssh-config-file)! Then you can just type `git remote add prod tji/website.git` etc

If you SSH into either server, you'll see a `git/website.git` folder with the bare git repo (just refs, no files). Peek at `git/website.git/hooks/post-receive` to see the code that's run when a new ref is received.

### 4. Deploy, e.g.
```
git push staging master
```
* Note: only 'master' can be deployed to prod, while any branch can be deployed to staging.
* Also note: your code needs to *change* something in order for the appropriate git hook to run. That is, there needs to be a new commit, a new ref, to trigger the post-receive hook. If you're clever with git maybe you can fix this for the team going forward, but for now it's simply something to be aware of. 