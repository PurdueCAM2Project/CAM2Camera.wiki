Welcome to the user documentation for the CAM2API. If you were unable to find the help you needed, or if you encountered an issue with out API, please let us know by email at cam2api@ecn.purdue.edu (note: check this email address). 

The first thing you need to do when using the API is to [authenticate yourself](#authentication) , and receive a JSON Web Token, which you will then provide to the request you send to the API. After that, depending on your permission level, you will be able to interact with the API. If you are a regular (non-admin) user, you will be able to [query our database](#query), and retrieve cameras' metadata that match your query. In addition to that, in case you are an admin user, you will also be able to [add new cameras](#post) to the database, as well as [update the existing ones]<#put>, or [delete cameras](#delete) from our database. For detailed description of each of these steps, read the corresponding section below.

<a name="authentication"></a> 
## Authentication
(Good luck Jianchang :) )

<a name="query"></a>
## Queries
When querying the CAM2 database through our API, you can use three different methods:
* retrieve all cameras from the database
* retrieve all cameras in the certain radius from a given geographical location
* retrieve certain numbers of cameras closest to a given geographical location
In addition to these three different types of queries, you can apply certain filters to your query results, as described [here](#filters). Note: all examples below are performed using [curl](https://curl.haxx.se/), but any other software with similar capabilities can be used.
### Retrieve all cameras
In order to get all cameras from the CAM2 database, you send a GET request to the API at the URI <cam2_domain>/cameras.json. The response to this request is a JSON representation of the cameras. 
For example:    
```bash
curl --request "GET" <cam2_domain>/cameras.json
```
### Query by radius
### Query by number
### Filters <a name="filters"></a>

<a name="post"></a>
## Adding new cameras

<a name="put"></a>
## Updating cameras

<a name="delete"></a>
## Deleting cameras