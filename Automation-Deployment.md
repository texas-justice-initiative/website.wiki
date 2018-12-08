After making changes to a Jupyter notebook or automation scripts, getting them approved, and merging into master, you should make sure that the cronjob picks up your changes.

### How to deploy to EC2

1. SSH into the EC2 box named **automation** in the N. Virginia region
2. Go into the `data-processing `directory
3. Make sure you are on master, then run `git pull`

That's all! If you don't have access to AWS, contact [Everett](https://github.com/wetchler). If you're not sure how to SSH into an EC2, refer to this [documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html).