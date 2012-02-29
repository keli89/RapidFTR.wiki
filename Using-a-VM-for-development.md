Rather than installing and running RapidFTR directly on your workstation/laptop/what-have-you, you can develop using a virtual machine. This will get you up and running more quickly. Performance may be noticeably slower than if you run "native." We'd recommend starting with a VM and setting up RapidFTR natively once you understand a bit about how the system works and only if you find the performance of the VM annoying.

The development VM was created using [Vagrant](http://vagrantup.com/), which uses [VirtualBox](https://www.virtualbox.org/). It should work regardless of the OS you're running (Mac OS X, Linux, or Windows) so long as you have VirtualBox installed.

Here are the instructions to get up and running.

*NOTE* -- for now you need to install Vagrant 0.8.x -- Vagrant 0.9.x makes breaking changes, and we haven't had a chance to update the image yet.

* [Set up Vagrant using these instructions](http://vagrantup.com/docs/getting-started/), stopping before running any command starting with `vagrant` (in the section "Your First Vagrant Virtual Environment") so that you have VirtualBox, Ruby, and Vagrant installed.
* From an empty directory (where you want to do your dev work) run
  `vagrant init rapidftr_20110926 https://s3.amazonaws.com/RapidFTR-dist/rails_developer_20110926.box`
* `vagrant up` to boot the VM
* Clone the repo (or copy or move an existing clone if you have one)
  `git clone git://github.com/jorgej/RapidFTR.git`
 or for read-write access to your own fork
 `git clone git@github.com:duelinmarkers/RapidFTR.git`
 substituting your own git username after the colon.
* `vagrant ssh` to log into the VM
* `cd /vagrant/RapidFTR`
* `bundle install`
* `sudo gem uninstall rake -v 0.9.2`
* `rake couchdb:create db:seed app:run` to start your dev server on port 3000. This can be access from your host machine (i.e. via your normal browser) on http://localhost:3000/ because port 3000 is forwarded from the host machine to the guest machine.
* Shut down the server with Ctrl-C or open a new terminal window, go to your working directory, and use `vagrant ssh` to open a new connection.
* Run `rake` from /vagrant/RapidFTR to see the test suite run and (hopefully) pass. You'll do this again whenever you think you've finished some work to be sure the test suite is passing.

The VM also has port 5984 forwarded, so this URL will work from the host machine to give you access to Futon, the CouchDB UI: http://localhost:5984/_utils/

