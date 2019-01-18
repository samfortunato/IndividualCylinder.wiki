# Frontend Routes

## Components

Main component structure:

* `Root`
  * `App`
    * `Top Nav`
    * `Left Nav`
    * (Main content)

## Routes

* `/`
  * `Ad`
  * Multiple `DynamicVideoList`s (containing `VideoInfoBadges`s)
    * (these display "mini-playlists" based on specific queries, ex: recommended videos, topics, etc.)

* `/signup`
  * `SessionForm`

* `/signin`
  * `SessionForm`

* `/feed/trending`
  * Dynamically generated `VideoInfoBadges`s
    * (these are components that display video thumbnails and info; can specify different sizes for different views)

* `/feed/subscriptions`
  * If no subscriptions:
    * `DynamicVideoList`s
      * ("mini-playlists" showing default subscription playlists)

* `/feed/library`
  * `DynamicVideoList`s
  * `UserInfoBadge`

* `/channel/:id`
  * `ChannelHeader`
    * `ChannelNav`
  * `DynamicVideoList`s
  * `FeaturedChannels`
  * `UserInfoBadge`

* `/watch?v=(videoId)`
  * `VideoPlayer`
  * `VideoInfo`
    * `LikeBar`
    * `ShareButton`
    * `PlaylistSaveButton`
    * `SubscribeButton`
  * `Comments`
    * many `Comment`s
      * `CommentActions` (like, dislike, reply)
      * `Replies
        * many `Comment`s
  * `DynamicVideoList` (for recommended videos)

* `/upload`
  * `VideoUploader`
    * `EditorTabs`
      * `VideoBasicInfoForm`
      * `VideoAdvancedInfoForm`

* `/video/:id/edit`
  * `VideoEditor`

* `/results?search_query=(searchQuery)`
  * `DynamicVideoList` (filtered for search query)

* `/account`
  * `UserInfoEditForm`