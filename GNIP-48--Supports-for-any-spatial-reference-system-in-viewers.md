==============================================================
GNIP 48 - Supports-for-any-spatial-reference-system-in-viewers
==============================================================

It is desirable that GeoNode should support rendering of datasets using any supported SRS by GeoServer (currently the viewers included in core based on GeoExt and Leaflet supports only 900913 and 4326).
 
Proposed By
===========
Josh Lieberman, Ben Lewis, Paolo Corti
 
Assigned to Release
===================
2.6
 
State
=====
Voting
+1 from Paolo Corti
 
Initial considerations
======================
How is doing GeoNode as of today with SRS rendering: actual GeoNode supports
visualization only for 900913 and 4326 (default is 900913, and is
specified by the DEFAULT_MAP_CRS setting [0]), though it can ingest
any shapefile or raster with any supported SRS from GeoServer. In the
case of 3408 GeoServer didn't recognize it directly, but it can be
force declared or the SRS database can opportunely extended (should be
an easy operation).

The source code that needs some modifications for having a GeoNode
supporting any SRS is here [1] and here [2].

[1] is pretty trivial, we need to have a _viewer_projection_lookup key
for any SRS we want to support (possibly one for each item in the
PROJ.4 database). The list of keys can be easily generated from the
PROJ.4 database, or we can find a different and cleaner way to handle
that (for example with a query to PROJ.4).

[2] is where the layer is sent to the map configuration: GeoNode
stores layer extent with EPSG:4326. In the case or a different
projection best thing would be to project the extent using GDAL (that
is already part of GeoNode). It is just a couple of lines for such an
operation.

Obviously the MAP_BASELAYERS setting [3] must be configured properly
with base maps exposed in the polar projection.

My observations are for using GeoNode with the default viewer
(GeoExplorer), but similar considerations may apply to the Leaflet
viewer.

Best thing to start the process is to create a new GNIP, maybe adding
those considerations. A GNIP is a GeoNode improvement proposal, and it
is the process, driven by the community, by which new features are
proposed and then added to GeoNode.
After we have the GNIP in place, a GeoNode developer should be able to
develop, test and deploy the new feature (maybe it can be done by
myself during the next code sprint in November).
I think there is quiet an interest for such a feature as I have seen
in the past people asking what to do in the mailing list to support a
different SRS than the default ones.

let me know if you need anything else

cheers
p

[0] https://github.com/GeoNode/geonode/blob/master/geonode/settings.py#L625
[1] https://github.com/GeoNode/geonode/blob/master/geonode/utils.py#L460
[2] https://github.com/GeoNode/geonode/blob/master/geonode/layers/views.py#L232
[3] https://github.com/GeoNode/geonode/blob/master/geonode/settings.py#L642