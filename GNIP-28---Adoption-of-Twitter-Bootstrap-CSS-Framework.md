===============================================================
GNIP X - Adoption of Twitter Bootstrap CSS Framework in GeoNode
===============================================================
 
********
Overview
********

Implement a new set of default templates in GeoNodePy using the Twitter Bootstrap CSS framework.

Initial work on this issue by Eldarion:

https://github.com/eldarion/geonode/commits/bootstrap
 
Proposed By
===========
Jeffrey Johnson
 
Assigned to Release
===================
TBD
 
State
=====
For Review and Comment
 
**********
Motivation
**********

As part of a broader plan to improve the UI/UX of GeoNode, the usage of a comprehensive and popular CSS framework provides numerous advantages. Bootstrap was chosen as a suitable CSS framework for the following reasons:

* Cross-browser HTML5 support
* The quality of Bootstrap's documentation (which itself serves as complete suite of practical examples)
* Easy style customization options by using LESS variables (as well as a vibrant community of contributed themes)
* Continued improvement in Bootstrap that GeoNode can take advantage of going forward
* Bootstrap's popularity amongst designers and developers will open up GeoNode to more potential contibutors

********
Proposal
********

Implement a new set of GeoNode templates using Bootstrap styles and javascript components.

Issues
======

There are some CSS clashes with Bootstrap and other GeoNode components (ExtJS and OpenLayers) which are remedied with some additional CSS in the GeoNode base template.


Testing
=======

This is a good opportunity to explore the usage of Selenium for automated functional testing of GeoNode.
 
Alternatives
============

Do nothing. 
 
********
Feedback
********

TODO
 
******
Voting
******