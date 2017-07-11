Welcome to the user documentation for the CAM2API. If you were unable to find the help you needed, or if you encountered an issue with out API, please let us know by email at cam2api@ecn.purdue.edu (note: check this email address). 

The first thing you need to do when using the API is to [authenticate yourself](#authentication) , and receive a JSON Web Token, which you will then provide to the request you send to the API. After that, depending on your permission level, you will be able to interact with the API. If you are a regular (non-admin) user, you will be able to [query our database](#query), and retrieve cameras' metadata that match your query. In addition to that, in case you are an admin user, you will also be able to [add new cameras](#post) to the database, as well as [update the existing ones](#put), or [delete cameras](#delete) from our database. For detailed description of each of these steps, read the corresponding section below.

<a name="authentication"></a> 
## Authentication
The authentication of CAM2API implements the client credential flow and it makes it possible to authenticate your request to the CAM2API without providing the identification every time. The access token would be a JWT type token and only stay valid for one hour. If you would like to extend the valid time for the access token, you can either request from the refresh_token endpoint before the refreshing time limit of the current access token wears out(1 day) or simply request for a new access token with client_id & client_secret.
![diagram](https://image.ibb.co/j6BZCv/Untitled_Diagram.pn)
1.  Your application requests authorization 

The request is sent to the /token/ endpoint of the authentication service:
   POST http://127.0.0.1:8000/token/
The request will include parameters in the request body:
Request Body Parameters          Value
client_id                        Required. Set it to the client_id you acquired after registering your app.
client_secret                    Required. Set it to the client_secret you acquired after registering your app.

Example:
```bash
curl -X POST http://127.0.0.1:8000/token.json -d client_id=<client_id> -d client_secret=<client_secret>
{
  "expires in": 3600
  "token": "eyJ0eXA...O6YKF44"
  "token_type": "JWT"
}
```
2. Use the access token to access CAM2API

The JWT token allow you to access to all endpoints of the CAM2API without authorizing client_id&client_secret every time

Example:
```bash
curl -X GET -H "Authorization: JWT eyJ0eXA...O6YKF44" http://127.0.0.1:8000/cameras.json
{
  "camera_id": 123,
  "city": "Shinjuku-ku",
  "country": "JP"
  "lat": 35.6895,
  "lng": 139.6917,
  "source": Google,
  "source_url": "www.google.com",
  "resolution_w": 1920,
  "resolution_h": 1080,
  ...
} 
```

3. Refresh the access token for CAM2API

The access token can only be refreshed within one day since it got issued. 

The request is sent to the /refresh_token/ endpoint of the authentication service.
  POST http://127.0.0.1:8000/refresh_token/
The request will include parameter in the request body:
Request Body Parameters                    Value
token                                      Required. Set it to access token before the refreshing time goes off.

Example:
```bash
curl -X POST http://127.0.0.1:8000/refresh_token.json -d token="eyJ0eXA...O6YKF44" 
{
  "token": eyJ0eXA...QiOjE0OT^C"
}
```
<a name="query"></a>
## Queries
When querying the CAM2 database through our API, you can use three different methods:
* retrieve [all cameras](#all) from the database
* retrieve all cameras in the certain [radius](#radius) from a given geographical location
* retrieve certain [number of cameras](#count) closest to a given geographical location
In addition to these three different types of queries, you can apply certain filters to your query results, as described [here](#filters). Note: all examples below are performed using [curl](https://curl.haxx.se/), but any other software with similar capabilities can be used.
<a name="all"></a>
### Retrieve all cameras 
In order to get all cameras from the CAM2 database, you send a GET request to the API at the URI <cam2_domain>/cameras.json. The response to this request is a JSON representation of the cameras. 
For example:    
```bash
curl --request "GET" <cam2api_domain>/cameras.json
```
<a name="radius"></a>
### Query by radius 
In case you want to retrieve all cameras that are in certain radius from a given geographical location, you need to send the query specifying latitude and longitude of that location, as well as radius in which you want these cameras to be. The response to this request is a list of cameras in a JSON representation. Note: For latitude we use negative number south of equator and positive north of equator, for longitude negative values west of Prime Meridian and positive values east of Prime Meridian. Unit for the radius is kilometers.
Example:
```bash
curl --request "GET" <cam2api_domain>/query/lat=20.12,lon=13.621,radius=12.json
```
In this example, the result would be a JSON representation of all cameras that are in the 12 kilometers radius from the point 20.12 degrees North, 13.621 East. Note: latitude and longitude can have up to 4 decimal places, while radius has to be an integer.
<a name="count"></a>
### Query by number
If you want to get certain number of cameras that are closest to a given geographical location, you need to send the query specifying latitude and longitude of that location, as well as the number of cameras that you want to receive. The response to this request is a list of cameras in a JSON representation. Note: For latitude we use negative number south of equator and positive north of equator, for longitude negative values west of Prime Meridian and positive values east of Prime Meridian.
Example:  
```bash
curl --request "GET" <cam2api_domain>/query/lat=-11,lon=0.4562,count=54.json
```
In this example, the result would be a JSON representation of 54 cameras that are closest to the point 11 degrees South, 0.4562 East. Note: latitude and longitude can have up to 4 decimal places, while count has to be an integer.
### Filters <a name="filters"></a>
In addition to the queries described above, you can specify your request even further by adding some query parameters (filters). **These filters are applied to all cameras in the database, after which your particular query is processed.** You can specify as many query parameters as you want, and they will be connected by logical AND. The list of available filters:
* _city_ - city where cameras are located
* _state_ - state where cameras are located (only applicable to the US)
* _country_ - country where cameras are located
* _camera\_type_ - type of the cameras (Non_IP or IP)
* _lat_ - latitude of the cameras
* _lat\_min_ - minimum latitude of all cameras (everything north of the latitude)
* _lat\_max_ - maximum latitude of all cameras (everything south of the latitude)
* _lng_ - longitude of the cameras
* _lng\_min_ - minimum longitude of all cameras (everything east of the longitude)
* _lng\_max_ - maximum longitude of all cameras (everything west of the longitude)
* _framerate_ - framerate of the cameras
* _framerate\_min_ - minimum framerate of the cameras
* _framerate\_max_ - maximum framerate of the cameras
* _source_ - provider of the cameras
* _resolution\_w_ - resolution width of the cameras
* _resolution\_w\_min_ - minimum resolution width of the cameras
* _resolution\_w\_max_ - maximum resolution width of the cameras
* _resolution\_h_ - resolution height of the cameras
* _resolution\_h\_min_ - minimum resolution height of the cameras
* _resolution\_h\_max_ - maximum resolution height of the cameras
* _id_ - camera id
* _video_ - is camera a video stream (True or False)
* _outdoors_ - is camera outdoors (True or False)
* _traffic_ - is camera recording traffic (True or False)
* _inactive_ - is camera inactive (True or False)
* _added\_before_ - specifying the latest date that the cameras were added at (MM/DD/YYYY)
* _added\_after_ - specifying the earliest date that the cameras were added at (MM/DD/YYYY)
* _updated\_before_ - specifying the latest date that the cameras were updated at (MM/DD/YYYY)
* _updated\_after_ - specifying the earliest date that the cameras were updated at (MM/DD/YYYY)

Examples:

Instead of just getting all cameras from the database, we may want to get all cameras from India that have framerate between 0.3 and 20 frames per second. In that case, we would send the following request:
```bash
curl --request "GET" <cam2api_domain>/cameras.json?country=Kenya&framerate_min=0.3&framerate_max=20
```
If we want to get 54 cameras closest to the latitude -11 degrees and longitude 0.4562 degrees that have been added to the database after July 4th of 2017, we would send the following request:
```bash
curl --request "GET" <cam2api_domain>/query/lat=-11,lon=0.4562,count=54.json?added_after=07/04/2017
```
<a name="post"></a>
## Adding new cameras
In case you have admin permissions, you will be able to add new cameras to the database. In that case, here is the list of attributes that each camera needs in order to be added to the database:

**Required**:
* _camera\_id_ - id of the camera (has to be unique)
* _lat_ - latitude where camera is located
* _lng_ - longitude where camera is located
* _ip_ or _url_ - one of the two, depending if you are adding IP or Non_IP camera (has to be unique)

**Highly suggested** (These can sometimes be determined from the latitutude-longitude combination, but in some cases this is not possible, so the data provided by the user is used instead):
* _city_ - city where the camera is located

**Optional**:
* _port_ - only relevant if it is an IP camera, if nothing specified default is 80
* _source_ - provider of the camera
* _source\_url_ - url of the camera provider
* _description_ - description of the camera (max 100 characters)
* _framerate_ - framerate of the camera (frames per second)
* _resolution\_w_ - resolution width of the image provided by the camera
* _resolution\_h_ - resolution height of the image provided by the camera
* _is\_video_ - camera is a video stream (True or False)
* _outdoors_ - camera is outdoors (True or False)
* _traffic_ - camera recording traffic (True or False)
* _inactive_ - camera is not active (True or False)

When POST request is sent to the server at the URI <cam2api_domain>/cameras, server will either respond with the camera's JSON showing the camera as added to the database, or it will return appropriate error code and the message describing the error that was encountered while adding camera to the database.

Example of a bash script adding a camera:
```bash
#!/bin/bash
DATA='{"camera_id": 13452,
       "city": "Nairobi",
        "ip": "10.0.0.11",
        "lat": -1.2804,
        "lng": 36.8163,
        "source": "google",
        "source_url": "www.google.com",
        "resolution_w": 1920,
        "resolution_h": 1080}'
curl --header "Content-Type: application/json" --data "$DATA" <cam2api_domain>/cameras/
```

<a name="put"></a>
## Updating cameras
_In progress_

<a name="delete"></a>
## Deleting cameras
If you are a CAM2 admin, you will have the permissions to delete cameras from our database using the API. In order to do this, you have to know the camera_id of the camera that you want to delete. Once you have that information, you need to send DELETE request to the API to the URL <cam2api_domain>/<camera_id>.json, and the selected camera will be deleted.

Example:
```bash
curl --request "DELETE" <cam2api_domain>/1234.json
```
In this example, camera with the camera_id 1234 would be deleted from the database