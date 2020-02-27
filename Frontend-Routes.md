The components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `MusicBar`

The following routes, defined in `App`, will render components between `NavBar` and `MusicBar`.
* `/` 
  * `Splash`
* `/login` 
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `UserShow`
* `/tracks`
  * `TrackIndex`
* `/tracks/:id`
  * `TrackShow`
  * `Comments`
    * `CommentItem`
      * `CommentForm`
* `/tracks/:id/edit`
  * `TrackForm`
* `/tracks/uploadTrack`
  * `TrackForm`