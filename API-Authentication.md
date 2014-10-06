**Work In Progress!**

## API Authentication

This page describes the authentication mechanism for the [HTTP API](https://github.com/hotosm/osm-tasking-manager2/wiki/API).

Users of the Tasking Manager web interface "log into" the application using their OSM credentials. [OSM's Oauth](http://wiki.openstreetmap.org/wiki/OAuth) system is used. Tasking Manager uses that system to retrieve the user's `id` and `display_name`.

What is important to note and is that Tasking Manager doesn't have its own authentication system. In particular Tasking Manager doesn't have user passwords in its database.

### Token-based HTTP Basic

One way to solve the problem involves using HTTP Basic with tokens.

Roles:

* TM = Tasking Manager Application
* TM Admin = the person who administrates TM
* App = the web application based on the TM API
* App Admin = the person who administrates App

Workflow:

1. App Admin creates an OSM user for App
2. App Admin logs into TM using that OSM user
3. App Admin goes to `/osmtm/token` to get a token
4. App Admin configures App to use OSM user + token as HTTP Basic credentials