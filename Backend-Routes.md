## HTML
* GET / StaticPagesController#root
## Users
* POST /api/users (sign up) 
* GET /api/users/:id - returns author page (feed of stories authored by requested user)
## Session
* POST /api/session (log in) 
* DELETE /api/session (log out)
## Stories
* GET /api/stories - stories index/feed
* GET /api/stories/:id - returns story
* POST /api/stories -publishes new story 
* PATCH /api/stories/:id -edit a story
* * limited to story author
* DELETE /api/stories/:id -delete a story 
## Faves
* POST /api/stories/:id/faves -fave a story 
* DELETE /api/stories/:id/faves -unfave a story 

