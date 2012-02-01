# GeoNode Projects

This page is an attempt to collect information about downstream projects using GeoNode as a base. Please email the geonode@librelist.com list with your project description to be included.

## UCDavis ICE

http://maps.ice.ucdavis.edu

Still in the early stages but will become the GIS repository for the
university lab I work for (20+ people). That means it will be where we
put all of our unique GIS data (at least 1 TB) for internal and external
retrieval. To get and idea of what that could mean, you can see a list
of projects we're working on right now on.

http://ice.ucdavis.edu

Our primary focus:
Making it easy to create web services from any of our data. Including
building groups that can be lumped together in separate WMS capabilites.
GIS data distribution including a raw data link and WCS services.
Metadata searching.

The only customization we've done so far is to change the upload to only
be allowed from selected members of our site. Also of note several of
our layers are fed from postgis outside of the geonode setup.

## Harvard WorldMap

WorldMap is a GeoNode project being developed by the Center for Geographic Analysis (CGA) at Harvard University to lower barriers for those who wish to explore, visualize, edit, collaborate with, and publish geographically referenced information.  WorldMap currently allows users to:

* Create and edit point, line or polygon layers online and link map features to multimedia content
* Search and display GeoRSS feeds from the Harvard Geospatial Library, YouTube, and Picasa.
* Display layers from ArcGIS REST services.
* View a list of saved edits made to a map and revert to previously saved versions of the map.
* Search for layers by keywords and geographic extent directly from a map page.
* Create custom URL's for maps
 
* WorldMap: http://worldmap.harvard.edu
* Github code: https://github.com/cga-harvard/cga-worldmap

## Montagne Aperte2

Montagne Aperte2 is Luca Cassagrande's GeoNode application. Once it is done, It will be used by engineers to publish services, data and maps. Some minor changes from the default version:

* Graphic
* GPX format for download (Required for hikers)
* Ushahidi integration (not yet defined)

http://www.montagneaperte.it

## Metro Boston Data Common

Metro Boston Data Common is basically a GeoNode instance,
although you wouldn't recognize it yet, since the core GeoNode
features aren't migrated to the custom templates yet. We're working on
it and will have it done by end of March.

http://metrobostondatacommon.org/