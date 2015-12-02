# Overview
The idea is to allow potential GeoNode users to easily and quickly evaluate the product in order to determine if it is a good solution for them and their requirements. A good solution would be the possibility to ship a self contained installer package for Windows servers, which can be easily used by the administrators or end users in order to test the GeoNode functionalities and cleanup the system afterwards.

## Proposed by
Alessio Fabiani ([GeoSolutions](http://www.geo-solutions.it))

Alessandro Parma ([GeoSolutions](http://www.geo-solutions.it))

## Assigned to release
None yet.

## Motivation
The purpose of this core development component is two-folds:
* Refactor and improve the existing Windows GeoNode installer work already done in the community to make it a point and click experience.
* Integrate the generation of the Windows installer in the automatic GeoNode build system that is powered by Jenkins.

GeoNode is a complex framework based on DJango, Python and GeoServer (hence Java). This means that an end user in order to install GeoNode itself shall install and configure several frameworks which in some cases have neither immediate nor intuitive deployment procedures which hinder the possibility of a widespread adoption for users with limited system administration skills but still highly interested in trying out its functionalities.


An hypotetical installer package should be easiest as possible to use and should allow users to avoid struggling with other packages installation and configuration. The installation package should provide a nice and user friendly interface which would guide users through questions and choices in order to help them to obtain a fair install without requiring advanced system administration skills. It should be robust and perform consistency checks on the packaged deployed in order to ensure that the system will work as espected after the installation, no matter what. Eventually, the installer package should be able to completely cleanup the target system, removing any environment variable created during the process and leave the system clean whenever the user would like to uninstall the packages; in our experience this is regularly forgotten requirement but still extremely important especially on training labs machines.


As mentioned above, while a fully enterprise installation cannot usually be performed with a simple point and click procedure (although IT Automation solutions like Puppet, Chef or Ansible are aiming to solve this problem) it is crucial to have available an Windows point-and-click installation package that can allow users without system administration skills to install and test complex solutions.

***

The following example describes the installation procedure [we](http://www.geo-solutions.it) built for the NATO Centre for Maritime Research and Experimentation (CMRE) for the CMRE IDA decision support sytem. 


_CMRE IDA_ is a web application that allows users to run and visually show on a map the Sound Propagation Models  (also known as SPM) outputs. The application provides also a set of capabilities to manage both the sound propagation profiles, input parameters and generated outputs. It is also possible to execute raster algebra operations against the available raster layers and the SPM outputs, using the Layer Attribute functionality.
The core components of the CMRE-IDA Infrastructure are GeoServer for performing ingestion, visualization, dissemination and processing of geospatial data, Octave, which is an Open Source engine to run Matlab procedures (e.g. the core models inside IDA are Matlab routines, MapStore, which is an Open Source WebGis that has been used to act as a front-end between the user and the back-end (GeoServer and Octave). In addition we used PosgreSQL with PostGIS spatial extensions as the DBMS.


While this is a typycal architecture to be deployed as distributed infrastructure on server class hardware, one of the requirements we received was to be able to install it on a Windows server in order to have new users rapidly test and evaluate the DSS prioto to embarquing into a fully enterprise installation.


The installer we built was based on the _Open Source Nullsoft Scriptable Install System_ (**NSIS** - http://sourceforge.net/projects/nsis/), the same used by the GeoServer Open Source project to create the Windows executables through the build system powered by Jenkins. Here below in Fig 1 you can find a screenshot of the initial splash screen.

![](http://imgur.com/egTuDDm)
Fig. 1

The wizard was, of course, multi-step. As an instance it asked the user to accept the software license terms before proceeding with the installation, see Fig 2.

![](http://imgur.com/7qFfBqv)
Fig. 2

It then allowed users to customize installation path while performing consistency checks on the validity of the chosen folder (i.e. checks for available disk space, existence of the parent path, preventing usage of non printable characters and spaces in the folder name to avoid eventual problems with GeoServer and so on), see Fig 3.

![](http://imgur.com/lpySRsh)
Fig. 3

While proceeding with the installation, the installation package was also configured to ensure that the target installation environment was correctly prepared with all the necessary tools and environmental variables. It infact checked wether required frameworks like Octave, PostgreSQL and Java had been already installed, and if not it automatically installed and configured them with wizards steps. It is important to account for situation where some of the required packages are already available on the target installation environmente and in such case make sure we make proper usage of them in order to prevent problems later or during an eventual uninstallation.

We have done similar package for other clients using a similar number of tools. It is worth to mention that during 2014 we created a similar installer for another client of ours, Acque SPA, since they wanted to installed a fully fledged SDI on their rugged laptops to allow their technicians to have an extensive subset of the cartography publish on the corporate SDI (which we developed for them). This involved skimming down their enterprise infrastructure and creating a windows installer for them that was able to:

1. Install and configure **GeoServer** with its prerequisites (i.e Java)
2. Install and configure **Postgresql** with **Postgis**
3. Install the basic cartography needed both vector and raster
4. Install the **OpenStreetMap** background data
5. Install **Nominatin** (_http://wiki.openstreetmap.org/wiki/Nominatim an Open Source geocoder based on OpenStreetMap data_) as the geocoder of choice
6. Install tiles for the **OpenStreetMap** background as computed offline

It is eventually worth to point out that the installer was based on the NSIS framework and it also allowed for updating at a later stage the cartography by updating the Postgresql tables in order to ensure the sustainability of the investment over time.

# Proposal
Here below we are going to provide technical details about the GeoNode installer we propose as outcome of this core development package.
