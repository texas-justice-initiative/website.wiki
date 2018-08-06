NOTE: These instructions are for TJI team members. If you are not a part of TJI and want to use or contribute to our code, [contact us](http://texasjusticeinitiative.org/contact/) and we'll help you get set up.

### 1. Install these things 
- [docker](https://www.docker.com/community-edition#/download)
- [docker compose](https://docs.docker.com/compose/install/)
- mysql database viewer, e.g. [Sequel Pro](https://sequelpro.com/download)
- [sass compiler](https://sass-lang.com/install). You'll want to install Sass globally.

### 2. You'll need SSH access to the server.

Ping `#development` on Slack to help you get set up (authorized_keys).

### 3. Copy the whole wordpress site to your local machine from staging
- Recommend using [SCP](https://linuxacademy.com/blog/linux/ssh-and-scp-howto-tips-tricks/). This command should do the trick:
```
scp -r root@ip.of.staging.server:/root/tji/ your_local_directory
```
- This will include the full database by default, so you don't need to initialize anything.
- Pro tip: skip all the root@ip nonsense, and set up an [SSH config file](https://github.com/texas-justice-initiative/website/wiki/Tips-And-Tricks#set-up-an-ssh-config-file)! Then you can just type `scp -r tji:/root...`

### 4. `cd your_local_directory/root/tji/`

### 5. Edit `docker-compose.yml`

The server is based on two docker containers -- one for the wordpress server, one for the database (mysql). We use docker-compose to start and connect these two. Locally, you'll need to edit `docker-compose.yml` to change a few things:
- Expose a port on the database so you can access it by adding these lines to the `db` section (under, say, `volumes`):
```
     ports:
       - "3307:3306"
```
- The above will set http://localhost:3307 to point to the database port (3306) on the database container. You can use any open port instead of 3307 if you like.
- Change the exposed port of the wordpress server from 80 to something else, since 80 is a privileged port and takes extra work to get your machine to let you run stuff on. So under `wordpress` change:
```
     ports:
       - "80:80"
```
to something like
```
     ports:
       - "8080:80"
```
- Now, http://localhost:8080 will point to the wordpress server (running on port 80 of the wordpress container)

### 6. `docker-compose up`
If you open your browser to localhost:8080 you should see the website!

### 7. Tweak database
However... all the links will be broken. We have one more step to fix this -- editing the database slightly. We need to change two rows in the `wp_options` table -- `siteurl` and `home` need to have an option_value of `http://localhost:8080/` (or whatever port you used). If you know how to do this on your own, go for it. If you need them, instructions to do it with SequelPro are below:
- Open SequelPro
- Click the '+' button in the bottom left to create a new, saveable connection
- Give it a name, e.g. TJI
- Enter the configuration parameters you see in the `docker-compose.yml` file. Right now, this looks like:
  - Host: 127.0.0.1 (you can type 'localhost' and sequelpro will change this for you to 127.0.0.1)
  - Username: tji
  - Password: (paste from docker-compose file)
  - Database: wordpress
  - Port: 3307 (or whatever you used in the docker-compose port mapping above)
- Click 'connect'
- Find the `wp_options` table
- Click the 'Content' button at the top to display the database content.
- Find two rows: `siteurl` and `home` and change their option_value to `http://localhost:8080/` (or whatever port you used)
- Be sure that the changes saved (hit enter after typing, so it doesn't leave the edited field unsaved)

### 8. Restart everything:
```
docker-compose down
docker-compose up
```
Open http://localhost:8080 and behold! (Note: your may have to hard-refresh your browser page, if it has cached any of the links).

### 9. Get ready to GitHub

You just copied the code from the server, but you want to be using the code from this repo to develop your changes. This repo represents the `/root/tji/www/html/wp-content/themes/tji/` subfolder of the full install. So you want to remove that from the files you just copied, and clone this repo to take its place. E.g.
```
cd root/tji/www/html/wp-content/themes/
rm -rf tji
git clone git@github.com:texas-justice-initiative/website.git tji
cd tji
```

### 10. Now you can `git branch/merge/push/pull/twerk` as usual

### 11. Sass compilation
To generate the [style.css](https://github.com/texas-justice-initiative/website/blob/master/style.css) and [style.css.map](/https://github.com/texas-justice-initiative/website/blob/master/style.css.map) that will update site styles, you'll need to have sass compile and compress the .scss files from the sass folder. From the top-level directory (one directory up from the sass directory), you'll run: 

```sass --style compressed sass/style.scss:style.css```

Both style.css and style.css.map files will be checked into github.