# Overview

The 2015 GeoNode Code Sprint / Summit will take place from February 2, 2015 to February 5 2015.  The event will take place concurrently in Venice, Italy, Washington, DC, and virtually.

# Agenda

There is a Google calendar for synchronizing activities among the multiple locations.  It is accessible at.

The agenda for Venice is at:
The agenda for DC is at: TBD

# Attendance
If you'd like to attend, please add your name to the Google Doc at: https://docs.google.com/spreadsheets/d/1_xPMpyz7xo9ZsAxxsdfzppTLMLGzUR21gSjCIWZ__BI/edit#gid=0

# Development Environments

Below are instructions for setting up new development environments.  We'll first need to install VirtualBox and Vagrant if they are not installed already.  As needed, we'll add "boxes" for precise64 and trusty64.

## GeoNode

The latest master branch of GeoNode can run on Ubuntu 14.04 LTS, Mac OSX, Windows 7 / Server 2008 R2, CentOS, and openSUSE.  https://github.com/geonode/geonode.  We'd recommend using Ubuntu 14.04 LTS (trusty64) as the guest operating system when fixing bugs or developing new features.  Generally speaking, only use other operating systems for compatibility testing.

### Ubuntu

The latest master branch of GeoNode is only compatible with Ubuntu 14.04 LTS.  Ubuntu 12.04 LTS should work, but may require some unique installation steps.  Run the following script to install the latest versions of VirtualBox and Vagrant.

```
sudo apt-get update
sudo apt-get install virtualbox
sudo apt-get install vagrant
sudo apt-get install virtualbox-dkms
```

### Mac OSX and Windows 7

Use the binaries found at the following locations.  Follow normal installation procedures.

- Install VirtualBox from https://www.virtualbox.org/wiki/Downloads
- Install Vagrant from http://www.vagrantup.com/downloads

### Download Boxes

Now that VirtualBox and Vagrant are installed, we need to add boxes to use.
```
vagrant box add precise32 http://files.vagrantup.com/precise64.box
vagrant box add trusty64 http://files.vagrantup.com/trusty64.box
```

