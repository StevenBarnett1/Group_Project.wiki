# User-facing routes

## `/login`

**Log in page**

This page displays a log in form

* `GET /login`
* `POST /login`
## `/signup`

This page displays a signup form.

Sign up page

* `GET /signup`
* `POST /signup`
## `/`

This page displays the ten most recent Questions and their Votes, as well as a navigation bar with login/signup or logout buttons. Each Question has an update and delete button if it belongs to the currently logged in user. Logged in users can Vote on the Questions on this page.

* `GET /`
* `POST /questions/:questionId(\d+)/votes`
* `DELETE /questions/:questionId(\d+)/votes/:voteId(\\d+)`
## `/Questions`

This page displays a form with which a logged in user can craft a new Question, as well as a navigation bar with login/signup or logout buttons.

* `POST /`
## `/questions/:id`
This page displays individual Questions with associated Comments and Votes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the question, this page also displays an update and delete button. Logged in users can vote on the questions and comments on this page, and can post comments. The logged in owners of those comments can update or delete them.

* `GET /questions/:id`
* `POST /questions/:id/votes/:voteId`
* `DELETE /questions/:id/votes/:voteId`
* `POST /questions/:id/comments`
* `DELETE /questions/:id/comments/:commentId`






Users:

get(users/sign-up)
-post route for user creation
get(users/log-in)
-post route for user login
get(users/:id)----------------
-post route for user deletion
-post route for user edit

Questions:

get(/)
-post route for question creation
get(/questions/:id(\\d+))
-post route for question deletion
-post route for question edit

Answers:

get(/questions/:questionId(\\d+)/answers) ------
get(/answers/:answerId(\\d+)) ------

Comments

get(/answers/:answerId(\\d+)/comments)
post(/answers/:answerId(\\d+)/comments)
delete(/answers/:answerId(\\d+/comments)
get(/comments/:commentId(\\d+))
post(/comments/:commentId(\\d+))
delete(/comments/:commentId/(\\d+))

Votes

None?