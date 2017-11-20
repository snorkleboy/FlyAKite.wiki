FlyAKite routes

Frontend Routes

+ /signup  -(login in from navbar popup)
+ /index   -also main page
+ /event/:eventID    -show page for specific event
+ /events/new -     -create event page
+ /event/edit/:eventID -edit specific event
+ /events/category/:categoryid -index page for category
is this how to search? i could also use this instead of the previous category index page, so my main index page will always be showing the result of a search, with the default set to all query params===null and it shows all events
***
GET api/events/search/?name={name} tag={tag} category={category}

***
API Endpoints


users


+ POST api/users - sign up
+ POST api/session -sign in
+ DELETE api/session -signout

Events



+ GET api/events/

+ GET api/event/:id - returns event

+ POST api/events - creates a event
+ PATCH api/events/:id - edit a event
+ DELETE api/events/:id - remove a event

bonus 

I am thinking of trying to get the index only once, and otherwise my front end will use that index to present different slices of it to the user . i.e on first load of /index it loads all events and categories and shows you maybe first 10 events, user clicks 'more' button it replaces the next 10 event id's into selected, user clicks 'outdoor' category button, it replaces the first ten that have catergory 'outdoor' into selected. 

?????? should I instead have my index only fetch a small number of relevant posts at a time but then have my searching be on the back end???????? 

components will have to check if they already have data onmount in store and only otherwise fetch data. This may cause some bugs with viewing a event of outdoor category and then going to indexpage/?category=outoor
as it will have one event in store.

edit- best solution I guess is to just put loaded:booloean into the store.ui

one solution I can come up with is to put the fetching of events and event related data into a hidden component on the root url which gets the full index and then disables itself. that way any route on my site will start off by getting the index and after that my front end should not need it again. (I dont think eventbrite is the kind of site where you need second to second updates of events) 

alternitevely I could have my backend send over a length value for the total number of something I could have my back end check against to tell whether it has a copy of the index. For example you would only have an entry for every category in the store if you had downloaded the full index, 