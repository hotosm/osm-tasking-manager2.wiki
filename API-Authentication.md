**Work In Progress!**

This page describes the authentication mechanism for the [HTTP API](https://github.com/hotosm/osm-tasking-manager2/wiki/API).

Users of the Tasking Manager web interface "log into" the application using their OSM credentials. [OSM's Oauth](http://wiki.openstreetmap.org/wiki/OAuth) system is used. The Tasking Manager uses that system to retrieve the user's `id` and `display_name`.

HTTP Basic

* TM = Tasking Manager Application.
* TM Admin = the person who administrates TM.
* App = the web application based on the TM API.
* App Admin = the person who administrates App.

Workflow

1. App Admin creates an OSM user for App.
2. App Admin logs into TM using that OSM user.
3. App Admin requests from TM Admin a TM password for that OSM user.
4. TM Admin generates a password for that OSM user, and adds it into the DB.
5. App Admin configures App to use OSM user + TM password for use with the TM API.