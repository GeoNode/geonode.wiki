# GNIP 23 - Add GeoRSS Layers such as Picasa and Youtube Feeds

## Overview
Add functionality to display GeoRSS feeds such as Picasa and Youtube as layers on a map.

##Pull Requests
https://github.com/opengeo/gxp/pull/161

## Proposed by
Matt Bertrand

## Assigned to Release
TBD.

## State
Generic GeoRSS feed source: [FeedSource.js](https://github.com/cga-harvard/gxp/blob/devfeeds/src/script/plugins/FeedSource.js) - extends LayerSource

Picasa: [PicasaFeedSource.js](https://github.com/cga-harvard/gxp/blob/devfeeds/src/script/plugins/PicasaFeedSource.js) - extends FeedSource, includes custom format.

Youtube: [YoutubeFeedSource.js](https://github.com/cga-harvard/gxp/blob/devfeeds/src/script/plugins/YouTubeFeedSource.js) - extends FeedSource, includes custom format.

[FeedSourceDialog](https://github.com/cga-harvard/gxp/blob/devfeeds/src/script/widgets/FeedSourceDialog.js) - UI for adding feeds, includes styling options. 

![GeoRSS Feed UI](http://i.imgur.com/NwlMI.png)

![GeoRSS Feed UI](http://i.imgur.com/5mpvb.png)

## Motivation
This feature was present on the original version of AfricaMap and needed to be available in WorldMap.

## Proposal

* Created a new generic GXP extension of LayerSource - FeedSource - that connects to the user submitted URL, and prepares the feed for display via OpenLayers.Layer.WFS and OpenLayers.Format.GeoRSS.  Created specific LayerSource extensions for Youtube and Picasa in order to customize their display via 'createFeatureFromItem' (to display a thumbnail for each point and when clicked play a video or enlarge a photo for example).

* Created a widget for users to enter the GeoRSS URL, type (generic, Youtube, Picasa), and perhaps keywords. 

 