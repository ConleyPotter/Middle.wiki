# Frontend Routes
* `Root`
    * `App`
        * `Navbar`
        * `Main` Top Level container for "/"
            * `SignupPopup` when not logged in
These routes will render components in between the `NavBar` and `Footer`
Note: Any word preceded by a ':' is a wildcard.
* `"/"`
    * `Login` Modal
    * `FeaturedStories`
        * `StoryIndexItem`
    * `StoryIndex`
        * `StoryIndexItem`
    * `PopularStories`
        * `StoryIndexItem`
    * `PersonalFeed`
        * `StoryIndexItem`
    * `SignupComponent` for when a user isn't logged in
* `/signup`
    * `Login` Modal
    * SignUp
    * Splash
* `stories/new`
    * `StoryEditor`
* `/stories/:storyId`
    * `StoryShow`
* `/stories/:storyId/edit`
    * `StoryEditor`
* `/comments/new`
    * ResponseForm
* `/comments/:commentId/edit`
    * ResponseForm
* `users/:userId`
    * `Profile`
    * `UserStoryIndex`
        * `UserStoryIndexItem`
    * `UserCommentIndex`
        * `UserCommentIndexItem`
