# Overview

This proposal aims to reuse as much as possible the GeoServer components, plugins and capabilities already in place in order to implement the A&A layer for the GeoNode resources.

The primary goal is to replace the current custom implementation of the GeoServer “Resource Access Manager” for GeoNode by using GeoServer standard components and protocols instead, improving the maintainability and compatibility of the project and allowing GeoNode rely solely on GeoServer plugins. 

The secondary goal is to make the communication between GeoNode and GeoServer more agile by keeping the Authorization rules for the GeoNode Resources constantly synchronized between the two servers, avoding to send them back and forth on each request, which may becomequite expensive as the number of resources groes.

The basic idea is the following one:

1. **Authentication**

   Everytime a user successfully access GeoNode, an “AUTH_KEY” is generated and associated to him by GeoNode itself through a specific Auth service. This key represents the user’s session and GeoNode will take care of its validity.
Every “OWS” request of a resource to GeoServer will be enriched with the “AUTH_KEY” into the query string.
Whenever GeoServer receives a request with an “AUTH_KEY” attached, asks the AuthKey Plugin to validate the user session against.
The AuthKey Plugin (http://docs.geoserver.org/2.7.0/user/community/authkey/index.html) relies to a “GeoNodeUserGroupService” (which can be both based on JDBC or HTTP-REST - there can be more than implementation accordingly to the system needs) in order to validate the “AUTH_KEY-USER” couple and get back the user’s roles (_It is worth to point out that by default GeoNode assigns to a user “USERXX” the role_).


2. **Authorization**

   The Authorization rules for the GeoNode resources must already be configured in the GeoServer Catalog, and must be associated to the users’ roles.
The GeoNode Administrators do not have to configure them manually, this can be done automatically by GeoNode throught a recent GeoServer improvement to the REST API which allows to manage the access rules remotely (https://github.com/geoserver/geoserver/wiki/GSIP-120 - _It is worth to point out that the GeoServer GSIP is currently not consistent and might need some more extra work before baing usable_).
Everytime a GeoNode user changes somehow the permissions of a GeoNode Reosurce, those are automatically uptaded to the GeoServer instances catalog via HTTP-REST.
Moreover the GeoNode command-line APIs must be updated in order to synchronize and clean-up the permissions on GeoServer whenever some issue occurs and/or the Authorization rules are out of sync.

In the next sections you will be able to find some more details on the proposed A&A implementation.

## Proposed by
Alessio Fabiani ([GeoSolutions](http://www.geo-solutions.it))

## Assigned to release
None yet.

## Motivation
As briefly introduced in the “Overview” the current implementation of the GeoNode/GeoServer security relies into an heavy customization of the GeoServer “Resource Access Manager”

The “**geoserver-geonode-ext**” (https://github.com/GeoNode/geoserver-geonode-ext) GeoNode subproject contains the current authentication and authorization implementations of the custom GeoServer modules for GeoNode. Without going into very technical details, the A&A implemented protocol currently works like below:

1. A “**GeoNodeCoockieProcessingFiler**” allows GeoServer to retrieve the credentials from the HTTP Cookies generated on GeoNode side. A “GeoNodeSessionAuthToken” is generated whenever the cookie has been recognized as valid. An “AnonymousAuthToken” is returned otherwise.

2. The “**GeoNodeAuthenticationProvider**” generates an in-memory “Authentication” object and injects them into the GeoServer “SecurityContextHolder” triggering the logging in of a GeoNode user which is not defined/stored into the GeoServer catalog.

3. The “**GeoNodeDataAccessManager**” takes care of the Authorization of the resources. Currently it may be configured using two different types of “GeoNodeSecurityClient”s:

   a. “_DefaultSecurityClient_”; this is the default implementation and asks for the Resources Authorization rules to a remote HTTP-REST Service provided by GeoNode itself. The service replies with a JSON list of available Layers along with “READ-WRITE” permissions for the authenticated user.

   b. “_DatabaseSecurityClient_”; this is an alternative implementation which reads the permissions directly from the GeoNode DB instead of triggering the HTTP-REST Service.


The two main issues with the previous approach are the following ones:

1. The usage of the cookie is a bit risky. It forces the GeoServer instance to live under the same GeoNode domain and this could be a very big constraint for some deployments having some different configuration. But this bond is even more sneaky. Think about a server which may be published under “www.mydomain.my” and also under “mydomain.my”. This is absolutely possible and legal, but if you want the cookie work with one server-name you must force an HTTP rewrite to that one forever.

2. The “DefaultSecurityClient” of GeoNode asks the whole list of layers (along with their permissions) to GeoNode via HTTP-REST. Even if there is a cache implemented on the GeoServer side, this approach may be quite heavy while the number of resources grows up. On the other side the “DataBaseSecurityClient” is a good alternative *only* if:

   a. GeoNode has been configured by using a DB as backend

   b. All the GeoServer instances can access directly to the GeoNode DB


The solution proposed here aims at:

1. Removing heavy customization of the GeoServer Security and Access Managers (other than security mechanisms)

2. Not using the cookies as a mechanism to fetch the users’ credentials

3. Not asking the whole list of accessible resources to GeoNode in order to create the Authorization rules for GeoServer


# Proposal
The proposal is split into two main topics: “Authentication” and “Authorization”.

## Authentication
The “Authentication” issue is to allow GeoServer to recognize as valid a user which has been already logged in into GeoNode.

We would like also to keep as unique contraint that GeoServer knows the GeoNode end-point and that is able to reach it and communicate with it via HTTP/HTTPS.

We also don’t want to make use of cookies or HTTP headers.

Given that requirements/constraints, the proposal is to allow GeoNode to make use of the GeoServer Key authentication module
 (http://docs.geoserver.org/2.7.0/user/community/authkey/index.html#key-provider-using-an-external-web-service)

The module allows a minimal form of authentication by appending a unique key in the URL that is used as the sole authentication token. 

A sample authenticated request looks like:

`http://localhost:8080/geoserver/topp/wms?service=WMS&version=1.3.0&request=GetCapabilities&authkey=ef18d7e7-963b-470f-9230-c7f9de166888`

Where "_authkey=ef18d7e7-963b-470f-9230-c7f9de166888_" is associated to a specific user.

GeoNode should be able to:

1. Generate and store expiring authkeys associated to the logged in users.

2. Expose an HTTP service wich allows to associate a user and role to a valid authkey.

Moreover:

1. Each user “userxxx” by default belongs to the group “USERXXX” which is translated to a GeoServer role “ROLE_USERXXX”.
There is no need to create those groups physically into GeoNode. It is sufficient that the GeoNode Auth service automatically attaches the role “ROLE_USERXXX” on the responses.

2. The GeoNode Auth service should return the list of groups associated to the user as roles, with a prefix which maybe for instance “ROLE_GROUPNAME”. This is not a constraint but also a good practice for Spring Security.


**NOTES**: The tricky part of this approach is that GeoNode ***must*** automatically inject the authkey parameter to each request sent to GeoServer. That means that the JavaScript GIS clients used by GeoNode must be modified accordingly.
Think for instance at the Map editing tool which must have a sort of “dynamic” Layer tree attaching the authkey parameter to each WMS link.

On GeoServer side the only plugin to implement is a “UserRoleService” which is able to communicate with GeoNode and transform the authkey into a User Principal which must be passed to the GeoServer Spring Security Context.

We can envisage two possible instances of “UserRoleService”s which may be used accordingly to the user needs:

1. An HTTP-REST (or Spring Remoting) based one; this one communicates with GeoNode via HTTP. The service validates an authkey and replies with a User along with the list of its Roles.

2. A JDBC based one; this one is able to access directly to the GeoNode DBMS and find a User along with the list of its Roles associated to a valid authkey. If the User cannot be found given an authkey, the session is not valid.


**NOTES**: The user and the Authentication roles must be already present on the GeoServer catalog. This concerns the next topic: “Authorization”.


## Authorization
This is the process allowing GeoServer to associate the access permissions (READ/WRITE) to a specific Resource. 

The GeoServer Authorization is based on Roles only, therefore we need to know:

1. The Roles associated to a valid User session

2. The access permissions associated to a GeoServer Resource

The Authentication mechanism (above) allows GeoServer to get information about the User session validity and about his Roles. This solves the point 1.

About the point 2, GeoServer must be able to find the Authorization rules into its Catalog somehow.

The idea here would be to allow GeoNode to manage remotely the Authorization rules through the following GeoServer Extension: REST API for access control

(https://github.com/geoserver/geoserver/wiki/GSIP-120)

The plugin enables GeoServer to expose HTTP-REST endpoints to manipulate Access Control rules remotely.

GeoNode must be improved in order to be able to correctly configure the GeoServer Access Control rules anytime the permissions of a Resource are updated.

In particular GeoNode should:

1. If a Layer is new or associated to a single Role, create/update into GeoServer Catalog a Rule like this:

   `{
    "geonode.layer_name.r": "ROLE_USERXXX",
    "geonode.layer.name.w": "ROLE_USERXXX"
    }`

2. If a Layer is write protected but can be viewed by anyone, create/update into GeoServer Catalog a Rule like this:

   `{
    "geonode.layer_name.r": "*",
    "geonode.layer.name.w": "ROLE_USERXXX"
    }`

3. If a Layer can be accessed by more Users or different Groups, create/update into GeoServer Catalog a Rule like this:

   `{
    "geonode.layer_name.r": "ROLE_USERXXX, ROLE_ANOTHERUSERXXX, ROLE_GROUPXXX",
    "geonode.layer.name.w": "ROLE_USERXXX, ROLE_ANOTHERUSERXXX, ROLE_GROUPXXX"
    }`


The same logic must also be implemented into the GeoNode command line tools “_updatelayer_” and “_importlayer_” in order to allow an Administrator to re-sync/fix the Layers’ permissions both on GeoNode and GeoServer side.


# Interaction with external clients and tools
It is worth to point out that this approach allows GeoServer to correctly expose the Layers to external GIS clients and tools too.

The old apporacìh using cookies does not allow to use GIS clients if external to the client browser sessions nor external desktop clients. As an instance it is not possible to use QGis desktop client with the GeoServer WMS unless the administrator creates specific users and roles into the GeoServer catalog.

The proposed approach allows to use the same credentials everywhere. Once the user obtained an _authkey_ from GeoNode, it can be used as WMS query parameter on every client without taking care of cookies or other session headers. The session is automatically check by the server under the hood and therefore whenever a client provides a valid _authkey_, the user is automatically Authenticated and Authorized into GeoServer.

On future improvements we could also envisage _permalinks_ or the possibility for the Administrator of GeoNode to assign static tockens which are unique and always valid (unless manually deleted) in order to avoid changing the client configuration everytime a new _authkey _is generated via GeoNode login procedure.


# Summary
The components which must be developed and/or improved for this proposal are summarized on the following spreadsheet:

* **GeoNode Auth Service**: _GeoNode service which takes care of the generated authkeys and their validity._
* **GeoNode Auth Key Client Side**: _Update to the JS GIS clients in order to automatically inject the authkeys to the OWS requests_
* **GeoNode HTTP/S “UserRoleService”**: _A GeoServer plugin which communicates with a GeoNode endpoint in order to retrieve the User’s associated Roles given a valid authkey_
* **GeoNode JDBC “UserRoleService”**: _A GeoServer plugin which is able to retrieve the User’s associated Roles from the GeoNode DB given a valid authkey_
* **GeoServer Access Control REST Endpoint**: _A GeoServer extension which allows to update the Catalog Access Control rules_
* **GeoNode Layer Permission Logic**: _Logic to create/update Access Control Rules via HTTP-REST into the GeoServer Catalog_
* **GeoNode Comman Line Tools Permission Logic**: _Logic to create/update Access Control Rules via HTTP-REST into the GeoServer_


# Useful links
* http://docs.geoserver.org/2.7.0/user/community/authkey/index.html 
* http://docs.geoserver.org/2.7.0/user/community/authkey/index.html#key-provider-using-an-external-web-service
* https://github.com/geoserver/geoserver/wiki/GSIP-120 
* https://osgeo-org.atlassian.net/browse/GEOS-6726 
