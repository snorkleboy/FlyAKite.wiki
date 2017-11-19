* root
  + app
    * nav bar
    * event list
    * categories
    * tags
   

+ nav bar
  * logo
  * browse
  * profile
    + sign in buttons
    + or profile options
  * create a event
  * route: all but signup
  * state: session[:currentuser]


+ event list
  * event list item
     * picture
     * description
   * route: /events
   * state: state.events[state.ui.selected]
      * event list will use array of selected event id's to create ordered list of events, allowing filtering, and minimizing http requests to see different slices of the index. 

+ event show page
  * event list item
  * full description
    +  registration
    +  bookmarking
    +  dates
    +  big description
  * route: /event/:eventid
    * currentuser.id must === event.author.id
  * state: session

+ event list item
   * img
   * description
    * state: event[params.eventid]

