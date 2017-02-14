Local VM Setup (Mac)
====================

1. If you don't already have homebrew installed, install it:
http://brew.sh/

1. From a terminal, execute the following commands, one at a time:
    ```
brew cask install virtualbox
brew cask install vagrant
vagrant plugin install vagrant-vbguest
```

1. Still in terminal, cd into the directory where you have checked out the `cuecount` repository. Then execute the following (one at a time) :
    ```
git checkout master
git pull
vagrant up
```
Note: `vagrant up` will take a few mins to run, especially your very first time as it will need to download the linux OS image we'll be using for our local VM.

1. While you wait, this may be a good time to [install Sequel Pro](https://sequelpro.com/download) if you haven't already. The following are the local database connection parameters that will work once `vagrant up` is finished.
    ```
host: 127.0.0.1
username: cuecount_db_user
password: cuecount123$
database: cuecount
port: 33060
```

1. Once `vagrant up` is finished, you should be all set with a working local copy of the app.

    Simply use the following domain + port to access it:

    [http://cuecount.vcap.me:8080](http://cuecount.vcap.me:8080/)

    **NOTE #1:** You will start with 0 users and 0 decision_posts. You will need to [sign up](http://cuecount.vcap.me:8080/signup) and then manually change your 'N' to a 'Y' directly for your user in the `userStatus` column of the `users` table in your **local** database.

    **NOTE #2:** You will see an error message "SMTP Error: Could not authenticate." This is normal because this local VM is not configured to send email. Your user is still created - you just won't receive the verification email.

1. **File Editing Magic**

    Feel free to modify your files locally, on your mac, using whatever editor or IDE you desire. There may be a 1 or 2-second delay after saving, but your changes will be saved and propagated to the VM automatically, so that you can simply:

    1. Edit your files locally
    1. Flip back to your browser
    1. Refresh
    1. See the effects of your changes
    1. Repeat

    ...just like usual. :)