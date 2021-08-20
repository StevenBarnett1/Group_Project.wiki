## Users: 
router.get(/users/:id(\\d+))
router.post(/users)
router.put(/users/:id(\\d+))
router.delete(/users/:id(\\d+))

## Questions:
router.get(/)
router.get(/questions/:id(\\d+))
router.post(/)
router.put(/questions/:id(\\d+))
router.delete(/questions/:id(\\d+))

## Answers:
router.get(/questions/:questionId(\\d+)/answers) ------
router.get(/answers/:answerId(\\d+)) ------
router.post(/questions/:questionId(\\d+)/answers)
router.put(/answers/:answerId(\\d+))
router.delete(/answers/:answerId(\\d+))

## Comments
router.get(/answers/:answerId(\\d+)/comments)
router.get(/comments/:commentId(\\d+))
router.post(/answers/:answerId(\\d+)/comments)
router.put(/comments/:commentId(\\d+))
router.delete(/comments/:commentId(\\d+))

## Votes
router.post(/questions/:questionId(\\d+)/votes)
router.put(/questions/:questionId(\\d+)/votes/:voteId(\\d+))
router.delete(/questions/:questionId(\\d+)/votes/:voteId(\\d+))
