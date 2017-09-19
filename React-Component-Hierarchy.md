## Functional Component Hierarchy
* `Root`
  * `App`
    * `Navbar`
    * `MainPage`
    * `Footer`

## NavBar
* `NavBar`
  * Components
    * `SessionButtonsContainer` + `SessionButtons`
      * State: `session`
    * `SearchBarContainer` + `SearchBarIndex`
      * State: `entities`, `tracks`
<br>
Note: All other components are rendered inside of `MainPaige`

## PlayBar
* `PlayBar`
  * `PlayButtonsContainer` + `PlayButtons`
    * State: `tracks`

## Users
* `UserContainer` + `User`
  * Route: `/#/users/:username`
  * State: `users[:id]`

* `TrackIndexContainer` + `TrackIndex`
  * Route: `/#/users/:username`
  * State: `users[:id]`, `tracks`
  * Components:
    * `TrackIndexItem`
      * State: `track[:id]`

* `UploadForm`
  * Route: `/#/upload`

* `DeleteForm`
  * Route `/#/delete`

## Tracks
* `TrackContainer` + `Track`
  * Route: `/#/tracks/:id`
  * State: `tracks[:id]

* `CommentIndexContainer` + `CommentIndex`
  * Route: `/#/tracks/:id`
  * State: `tracks[:id]`, `comments`

* `EditFormContainer` + `EditForm`
  * Route: `/#/edit`
  * State: `tracks[:id]`

* `AddCommentForm`
  * Route: `/#/tracks/:id`
* `DeleteForm`
  * Route `/#/delete`

## Session
* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`
