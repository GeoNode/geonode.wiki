# Overview

The 2015 GeoNode Code Sprint / Summit will take place from February 2, 2015 to February 5 2015.  The event will take place concurrently in Venice, Italy, Washington, DC, and virtually.

# Agenda

There is a Google calendar for synchronizing activities among the multiple locations.  It is accessible at.

The agenda for Venice is at:
The agenda for DC is at: TBD

# Attendance
If you'd like to attend, please add your name to the Google Doc at: https://docs.google.com/spreadsheets/d/1_xPMpyz7xo9ZsAxxsdfzppTLMLGzUR21gSjCIWZ__BI/edit#gid=0

# Development Environments

Below are some instructions for setting up new development environments.

## GeoNode

To set up a GeoNode development environment, you first need to install VirtualBox and Vagrant.  You'll then

### Ubuntu

```
sudo apt-get install virtualbox
sudo apt-get install vagrant
sudo apt-get install virtualbox-dkms
```

### Mac OSX

- Install VirtualBox from https://www.virtualbox.org/wiki/Downloads
- Install Vagrant from http://www.vagrantup.com/downloads

### Download Boxes

Now that VirtualBox and Vagrant are installed, we need to add boxes to use.
```
vagrant box add precise32 http://files.vagrantup.com/precise64.box
vagrant box add trusty64 http://files.vagrantup.com/trusty64.box
```

