## Frontend Routes

Components are organized according to the pattern below:

* `Root`
  * `UserAuth`
    * `MainApp`
      * `Header`
      * `Side-Nav`
      * (main component goes here)

The following routes will be defined in UserAuth:

* `/signin`
  * `SessionForm`
* `/signup`
  * `SessionForm`

The following routes will be defined in MainApp after the Header and Side-Nav:

* `/`
  * `VideoIndex`
    * `VideoIndexItem`
* `/watch/:videoId`
  * `VideoShow`
  * `VideoIndex`
  * `CommentForm`
  * `CommentIndex`
    * `CommentIndexItem`
* `/upload`
  * `VideoForm`
* `/video/:videoId/edit`
  * `VideoForm`
* `search/:query`
  * `SearchVideoIndex`
    * `SearchVideoIndexItem`
* `/channel/:channelId`
  * `ChannelShow`
    * `VideoIndex`
      * `VideoIndexItem`
    * `SubscriptionIndex`
    * `PlaylistIndex`
      * `PlaylistIndexItem`
    
