FlyAKite routes

Frontend Routes

+ /signup  -(login in from navbar popup)
+ /index   -also main page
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


I am thinking of trying to get the index only once, and otherwise my front end will use that index to present different slices of it to the user . i.e on first load of /index it loads all events and categories and shows you maybe first 10 events, user clicks 'more' button it replaces the next 10 event id's into selected, user clicks 'outdoor' category button, it replaces the first ten that have catergory 'outdoor' into selected. 

components will have to check if they already have data onmount in store and only otherwise fetch data. This may cause some bugs with viewing a event of outdoor category and then going to indexpage/?category=outoor
as it will have one event in store.

best solution I can come up with is to put the fetching of events and event related data into a hidden component on the root url which gets the full index and then disables itself.

alternitevly I could give my category table entries a length which I could quickly check against and only then make a request for a copy of all events, categories, and tags. 