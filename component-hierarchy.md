* root
  + app
    * nav bar
    * event list
    * categories

   

+ nav bar
  * [browse,profile, create event] button list
     * needs current user info
     * rendered on all routes other than /signup
        * profile might become its own component that will render either profile/signout buttons or login/signup buttons. would be passed current user info from navbar

+ event list container
 * route: /index/?params
  * event list
    * event list item
    * 
    * gets events from container and renders eventListItems for each one it gets
    * gets index on mount, displays from events loaded into state using query params
  * categories
    * gets categories from container, displays them in a horizontal list as links that change query params of index page
   

+ event show page
  * event list item 
  * description
  * route: /events/:eventid
    * redirect if current_user !== author

+ event list item
   * img/link to show page
   * description
   

