FlyAKite routes

Frontend Routes

+ /signup  -(redirected to signup page if trying to create, edit, bookmark or register event)

+ /index   -all events
+ /index/category/:category.id - shows only events from category
+ /events/:eventID     -show page for specific event
+ /events/new -        -create event page
+ /event/edit/:eventID -edit specific event

API Endpoints

users

+ POST api/users - sign up
+ POST api/session -sign in
+ DELETE api/session -signout
+ Get api/users - get users

Events

+ GET api/events/ - gets all events
+ GET api/event/:id - returns specific event
+ POST api/events - creates a event
+ PATCH api/events/:id - edit a event
+ DELETE api/events/:id - remove a event

category
+ GET api/categorys -returns all categories

bonus routes:
+ /index/?name=null category=null  - default case that shows all events
+ /index/?name={name} category={category.id} - shows events matching name or category

possible bonus routes
+ /index/?name=null&category=null&page=3&num=10   - only display a small number of matching events at a time. This would result in many more ajax calls but for much less data each time.  is fetching the whole index once but only once better than fechting half the index over a multitude of calls? 
