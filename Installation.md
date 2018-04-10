# Installation

### Node.js installation

if you don't have node.js installed on your server, you could use [nvm](https://github.com/creationix/nvm) to download the latest version of Node.js.
You could use the command `nvm install "Version of Node.js"`. If you did this, you are ready to run the
application.

### Initialisation

First of all download the costufi.zip or use `git clone`. If you did this you can
go into the core folder and just run `npm install`. This will do the job.

### Setting up the database with bare mysql
1. You go into the `mysql bash`
2. You have to setup a database for costufi. Ideally with a new user, but this is up to you.
3. Then you select the database
4. Run `source /path/to/costufi.sql`

### Setting up the database with phpmyadmin
1. Log in into your phpmyadmin webinterface
2. Click on User Accounts in the Navbar


![IMG](images/php2.png)

3. Below your users there is a button for creating a `new user`. Click that and declare a `username`
and a password. **You have to check the checkboxes like me in the next image**. 

<img src="images/php1.png" alt="Image"/>

4. After this you have to click on the database you created recently and click on `Import`, search for it and then hit go.

<img src="images/php3.png" alt="Image"/>

### Edit the `settings.json`

Learn [here](https://github.com/precodeeu/costufi/wiki/Settings) how to edit the settings correctly, that your Database-Connection is working correctly.