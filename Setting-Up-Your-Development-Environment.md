# Getting Started

## Step 1: Install VirtualBox and Vagrant

* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Vagrant](http://downloads.vagrantup.com/)

## Step 2: Make the Virtual Machine

Before you begin, make sure you're developing on a case-sensitive filesystem. This is almost certainly the case for Linux users.

If you're on OS X, (1) make a case-sensitive disk image using the application called `Disk Utility`.  Open `Disk Utility` and create a new disk image like here:

![](http://i.imgur.com/l6CKweP.png)

Then `cd` to that disk image, and `git clone` the EA Forum within that disk image.

## Step 3: Run the following submodules

Check out the submodules (except config/cap-tasks, which is only relevant for production):

    /path/to/eaforum$ git submodule init
    /path/to/eaforum$ git submodule deinit config/cap-tasks
    /path/to/eaforum$ git submodule update

## Step 4: Run the Vagrantfile

The `Vagrantfile` is in the root of the repository. `cd` there and run `vagrant up`, then wait a little.  It may take a while. (Typical runtimes on Alex's laptop are 10-20 minutes.)

### Errors and Solutions

```
ERROR: pkg5 is not a legal parameter in an Ansible task or handler
Ansible failed to complete successfully. Any error output should be
visible above. Please fix these errors and try again.
```

Ensure that you're using the latest version of Ansible (`ansible --version` should be at least 2.1).

```
TASK [Create lesswrong DB user] ************************************************
fatal: [default]: FAILED! => {"failed": true, "msg": "Failed to set permissions on the temporary files Ansible needs to create when becoming an unprivileged user. For information on working around this, see https://docs.ansible.com/ansible/become.html#becoming-an-unprivileged-user"}
```

Add this line to `ansible.cfg` (run `ansible --version` to find the path on your machine):

```
allow_world_readable_tmpfiles = True
```

## Step 5: Start the Actual Server

Start the paster server:

    /path/to/eaforum$ vagrant ssh
    vagrant@precise64:~$ cd /vagrant/r2
    vagrant@precise64:/vagrant/r2$ paster serve --reload development.ini

If you see `2015-07-05 23:00:23 : WSGIServer starting up`, that means the server is running -- go to the next step.

Here's an example of the [command history](http://pastebin.com/CE1D7Zi4) from all the above steps, and the [full terminal output from this](http://pastebin.com/WhtptUhM). 

## Step 6: Browse

You can now point your browser to http://localhost:8080 and get sensible-looking pages. An `admin` user has been created with a default password of `swordfish`.

## Step 7: Run Tests

A partial implementation of manual tests is located in test/manual.txt; see issue #35 for the issue relating to automated testing.

## Step 8: Contribute!

TrikeApps updates the site based on pull requests through GitHub - Peter is handling these at the moment. 

# Additional Resources

* You can see questions and answers with a Less Wrong developer [here](http://lesswrong.com/lw/7x1/prize_for_the_best_introduction_to_the_lesswrong/) (note that the deadline has passed for the prize described in the post).