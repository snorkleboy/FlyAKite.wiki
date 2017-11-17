FlyAKite routes

Frontend Routes

+ /signup  -(login in from navbar popup)
+ /browse   -also main page
+ /users/:userId - user profile
+ /event/:eventID    -show page for specific event
+ ?*? /event/:userID/:eventID    -show page for specific event open to only some
+ /events/new -     -create event page
+ /event/event/:eventID/edit -edit specific event

API Endpoints


*** if its a single page app it feels like it would be clearer to leave standard restful routes under their model name and keep the api route reserved for non standard type requests such as searching and ajax calls to other sites. thoughts?

users


+ POST /users - sign up
+ POST /session -sign in
+ ?*? DELETE?

Events

is this how to search?
***
GET api/events/search/?name={name} tag={tag} category={category}

should I also have a GET for 
GET events/categoryID and 
GET events/tagID

***

+ GET /events -events
+ GET /event/:id - returns event

+ POST /events - creates a event
+ PATCH /events/:id - edit a event
+ DELETE /events/:id - remove a event