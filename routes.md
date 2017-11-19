FlyAKite routes

Frontend Routes

+ /signup  -(login in from navbar popup)
+ /browse   -also main page
+ /event/:eventID    -show page for specific event
+ /events/new -     -create event page
+ /event/edit/:eventID -edit specific event

API Endpoints


users


+ POST api/users - sign up
+ POST api/session -sign in
+ DELETE api/session -signout

Events

is this how to search?
***
GET api/events/search/?name={name} tag={tag} category={category}

should I also have a GET for 
GET events/categoryID and 
GET events/tagID

***

+ GET api/events/

???+ get api/events/?lim=10  get 10 events
+ GET api/event/:id - returns event

+ POST api/events - creates a event
+ PATCH api/events/:id - edit a event
+ DELETE api/events/:id - remove a event