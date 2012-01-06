===========================================
GNIP X - CSW Metadata Format Transformation
===========================================
 
********
Overview
********
Enable GeoNode to provide metadata in various metadata formats from the underlying OGC:CSW implementation.
 
This will also allow for users to request metadata in the format of their choice, as per support by the GeoNode OGC:CSW.
 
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
 
`GeoNode <http://geonode.org/>`_'s primary metadata support is ISO 19139:2007.  pycsw allows for transformation between metadata formats when presenting metadata records.

Allowing for metadata transformation will add value to users who can work with a given metadata format of their choice.  This will also add value as a result of `GNIP 4 <https://github.com/GeoNode/geonode/wiki/GNIP-4-----Accept-XML-Metadata-with-Uploaded-Layer-Data>`_.

********
Proposal
********
pycsw
=====
Utilize pycsw's functionality to transform metadata into a given outputSchema.  Enhance and fix pycsw as required.

Issues
======

The ability to do metadata transformation is dependent on the underlying OGC:CSW implementation.  Currently, pycsw is able to perform metadata transformation.

Testing
=======
Provide test mechanisms to demonstrate interoperability with pycsw. TODO: need to further clarify
 
Alternatives
============
Do nothing
 
********
Feedback
********
 
******
Voting
******