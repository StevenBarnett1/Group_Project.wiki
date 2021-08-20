# API-ROUTES
   This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
   * A logged in user may see their user profile, create a user, edit their information, or delete their account without causing a refreshing/redirect.
      * router.get(/users/:id(\\d+))
      * router.post(/users)
      * router.put(/users/:id(\\d+))
      * router.delete(/users/:id(\\d+))

## Questions
   * A logged in user may see all of the questions posted, add questions, navigate to a specific question, edit a specific question, and delete a specific question without causing a refreshing/redirect.
      * router.get(/)
      * router.get(/questions/:id(\\d+))
      * router.post(/)
      * router.put(/questions/:id(\\d+))
      * router.delete(/questions/:id(\\d+))

## Answers
   * A logged in user may see all the answers posted to an answer, navigate to a specific answer, add answers to a specific question, edit a specific answer, and delete a specific answer without causing a refreshing/redirect.
      * router.get(/questions/:questionId(\\d+)/answers) ------
      * router.get(/answers/:answerId(\\d+)) ------
      * router.post(/questions/:questionId(\\d+)/answers)
      * router.put(/answers/:answerId(\\d+))
      * router.delete(/answers/:answerId(\\d+))

## Comments
   * A logged in user may see all the comments posted to an answer, navigate to a specific comment, add comments to a specific answer, edit a specific comment, and delete a specific comment without causing a refreshing/redirect.
      * router.get(/answers/:answerId(\\d+)/comments)
      * router.get(/comments/:commentId(\\d+))
      * router.post(/answers/:answerId(\\d+)/comments)
      * router.put(/comments/:commentId(\\d+))
      * router.delete(/comments/:commentId(\\d+))

## Votes
   * A logged in user may add an upvote to a specific question, change the upvote to a downvote, and delete the upvote without causing a refreshing/redirect.
      * router.post(/questions/:questionId(\\d+)/votes)
      * router.put(/questions/:questionId(\\d+)/votes/:voteId(\\d+))
      * router.delete(/questions/:questionId(\\d+)/votes/:voteId(\\d+))
