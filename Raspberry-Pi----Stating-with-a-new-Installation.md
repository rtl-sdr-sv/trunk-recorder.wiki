### The first thing to do with a new installation:
* Change default user
* Change default password
* Disable root user
* Change hostname
### Change default user
Taken from: [ModMyPi | How to Change the Default Account Username and Password](https://www.modmypi.com/blog/how-to-change-the-default-account-username-and-password)

In order to change the username 'pi' we will have to login as the root user, since it is not possible to rename an account while your logged into it. To log in as root user first we have to enable it, to do so type the following command while still logged in as the default pi user:

`sudo passwd root`

Choose a secure password for the root user. You can disable the root account later if you wish.<br/>
Now logout of the user pi using the command:

`logout`

Note: This can't be done when logged remotely (ssh for example). This has to be done directly using a keyboard, and a monitor attached to the Rpi.
And then logout back in as the user 'root' using the password you just created.

Now we can rename the the default pi user name. The following method renames the user 'pi' to 'newname'. Type the command:

`usermod -l newname pi`

Now the user name has been changed. 

The user's home directory name should also be changed to reflect the new login name:

`usermod -m -d /home/newname newname`

Now logout and login back in as newname.

### Change default password
You have to change the default password from raspberry to something more secure by typing following command and entering a new password when prompted:

`passwd`

### Disable root user
For security purposes we will disable the root user account again but first double check orion still has 'sudo' privileges. Check the following update command works:

`sudo apt-get update`

If it works then you can disable the root account by locking the password:

`sudo passwd -l root `

### Change hostname
We also are going to change the hostname to _recorder_, type the following command.

`sudo raspi-config`

It will show a menu called 'Raspberry Pi Software Configuration Tool', we will select the 'Advanced Options'

![Advanced Options](https://cdn.makeuseof.com/wp-content/uploads/2013/06/advanced-options.jpg)

Select A2 Hostname

![A2 Hostname](http://www.lowefamily.com.au/wp-content/uploads/2015/06/09-Advanced-Options-A2-Hostname.png)
