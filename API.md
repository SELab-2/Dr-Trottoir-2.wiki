# API
All endpoints are under the `/api` url.  
Miro with all API Endpoints:  
https://miro.com/app/board/uXjVPg7IgSc=/?share_link_id=718216349886 

Authentication is passed as a header `Authentication: bearer {token}`.

## Buildings

### GET `/building/{buildingID}`
Get building info  
  
**Params:**  

**Returns:**  
Building with given buildingID

***

### GET `/building/{buildingID}/owners`
Get owners of building  
  
**Params:**  

**Returns:**     
List with all owners of building with given buildingID

***

### POST `/building`
Add new building  
  
**Params:**  
`todo` building info
  
**Returns:**     

***

### PUT `/building/{buildingID}`
Update building information  
  
**Params:**  

**Returns:**  

*** 

### PUT `/building/{buildingID}/owner/{userID}`
Add user as owner
  
**Params:**  

**Returns:**  


*** 

### DELETE `/building/{buildingID}`  
Delete building
  
**Params:**  

**Returns:**  

*** 

### DELETE `/building/{buildingID}/owner/{userID}`  
Delete user as owner
  
**Params:**  

**Returns:**  


## User

### GET `/user/{userID}` 
Return user information by id
  
**Params:**  

**Returns:**  

*** 

### GET `/user`  
Return user information by auth token
  
**Params:**  

**Returns:**  

*** 


### GET `/user/buildings`  
Return all owned buildings
  
**Params:**  

**Returns:**  

*** 

### POST `/user/auth`  
Log in
  
**Params:**  

**Returns:**  

*** 

### POST `/user`  
Add new user
  
**Params:**  

**Returns:**  

*** 

### PUT `/user/{userID}`  
Update user information
  
**Params:**  

**Returns:**  

*** 

### DELETE `/user/{userID}`  
Delete user
  
**Params:**  

**Returns:**  


## Tour

### GET `/tour/{tourID}`  
Return tour by id
  
**Params:**  

**Returns:**  
Returns the tour from the giving tourID.
*** 

### GET `/tour/{tourID}/buildings`  
Return buildings in tour (in order)
  
**Params:**  

**Returns:**  
`buildings` List of building that are in the given tour
*** 

### POST `/tour`  
Add a new tour
  
**Params:**  
`name` Name of the tour,
`region` ID of the region

**Returns:**  
`id` ID of the new tour
*** 

### POST `/tour`  
Add new tour version of existing tour
  
**Params:**  
`id` ID of the tour to duplicate

**Returns:**  
`id` ID of the new tour
*** 

### PUT `/tour/{tourID}`  
Update tour information
  
**Params:**  
Default as in Django Rest API
**Returns:**  
Default as in Django Rest API
*** 

### DELETE `/tour/{tourID}`  
Delete tour (and all previous versions?)
  
**Params:**  
Default as in Django Rest API
**Returns:**  
Default as in Django Rest API

## Schedule

### GET `/schedule/{scheduleID}`  
Return schedule by id
  
**Params:**  

**Returns:**  

*** 

### GET `/schedule`  
Return schedule for logged in user
  
**Params:**  

**Returns:**  

*** 

### POST `/tour/{tourID}/schedule`  
Add new schedule to tour
  
**Params:**  

**Returns:**  

*** 

### PUT `/schedule/{scheduleID}`  
Update schedule information
  
**Params:**  

**Returns:**  

*** 

### DELETE `/schedule/{scheduleID}`  
Delete Schedule
  
**Params:**  

**Returns:**  


## Visit

### GET `/visit/{visitID}`  
Return visit by id
  
**Params:**  

**Returns:**  

*** 

### GET `/visit/{visitID}/photos`  
Return images linked to visit
  
**Params:**  

**Returns:**  

*** 

### POST `/building/{buildingID}/visit`  
Add new visit to building with id
  
**Params:**  

**Returns:**  

*** 

### POST `/visit/{visitID}/photo`  
Add new image to visit
  
**Params:**  

**Returns:**  

*** 

### PUT `/visit/{visitID}`  
Update visit information
  
**Params:**  

**Returns:**  

*** 

### DELETE `/visit/{visitID}`  
Delete visit
  
**Params:**  

**Returns:**  

*** 


## Photo

### GET `/photo/{photoID}`  
Return photo by id﻿
  
**Params:**  

**Returns:**  

*** 

### PUT `/photo/{photoID}`  
Update image information
  
**Params:**  

**Returns:**  

*** 

### DELETE `/photo/{photoID}`  
Delete image
  
**Params:**  

**Returns:**  

