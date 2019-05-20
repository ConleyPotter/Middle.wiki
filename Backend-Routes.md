# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users/:userId` - returns the user information of displayed articles and for the (BONUS) user search feature
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `articles`
* `GET /api/articles` - returns relevant articles (filtered by follows of the user or most popular if demo)
* `GET /api/articles/:id` - return an article specified
* `POST /api/articles` - creates an article
* `PATCH /api/articles/:id` - edit an article
* `DELETE /api/articles/:id` - remove an article

## `comments`
* `GET /api/articles/:article_id/comments` - returns the comments for a particular article
* `POST /api/articles/:article_id/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - remove a comment

## `follows`
* `POST /api/users/:user_id/follows` - User A follows User B (with a user_id of :user_id)
* `DELETE /api/users/:user_id/follows` - User A unfollows User B (with a user_id of :user_id)

## `claps`
* `POST /api/articles/:article_id/claps` - a user adds a clap to an article (with an id of :article_id)
* `DELETE /api/articles/:article_id/claps` - a user removes a clap from an article (with an id of :article_id)

Note: The GET route for comments is nested under articles because comments can only be left on articles, so they should only be associated that way. There is no GET for follow or claps because they should only be accessed through the information sent up with users and articles respectively. Because they represent join tables, they do not need their own individual slice of state.