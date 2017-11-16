FlyAKite routes

Frontend Routes

/login
/signup
/browse - homepage
/users/:userId - user profile
/events/new - create a chirp
/events/:chirpId - chirp show
/events/:chirpId/edit - update a chirp

API Endpoints

users

GET /api/users - returns the user information for the User Search feature
POST /api/users - sign up

Events
GET /api/events/categories
GET /api/events - returns relevant events (filtered by data/params)
GET /api/events/:id - returns events
POST /api/events - creates a event
PATCH /api/events/:id - edit a event
DELETE /api/events/:id - remove a event
