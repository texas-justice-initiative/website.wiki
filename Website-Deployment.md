We have bare git repos with git hooks on our staging and production servers to facilitate deployment. Have a look at [this guide](https://gist.github.com/noelboss/3fe13927025b89757f8fb12e9066f2fa) for an idea of how it's set up.

### 1. Run and test your changes [locally](DevelopingLocally)

### 2. Make sure your public SSH key is stored on the server
Hit up `#development` in Slack if you don't.

### 3. Set up the appropriate git remotes
```
git remote add prod tji:git/website.git
git remote add staging tji-staging:git/website.git
```
NOTE: It's recommended that you set up an [ssh config file](https://nerderati.com/2011/03/17/simplify-your-life-with-an-ssh-config-file/) so you can literally use `tji` or `tji-staging` as above. However, sans-config file, replace that part with user@ip as you would for any other SSH connection.

If you SSH into either server, you'll see a `git/website.git` folder with the bare git repo (just refs, no files). Peek at `git/website.git/hooks/post-receive` to see the code that's run when a new ref is received.

### 4. Deploy, e.g.
```
git push staging master
```
* Note: only 'master' can be deployed to prod, while any branch can be deployed to staging.
* Also note: your code needs to *change* something in order for the appropriate git hook to run. That is, there needs to be a new commit, a new ref, to trigger the post-receive hook. If you're clever with git maybe you can fix this for the team going forward, but for now it's simply something to be aware of. 