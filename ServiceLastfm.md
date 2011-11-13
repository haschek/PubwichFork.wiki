# Last.fm service class

The Last.fm service allows to create boxes with your recently listened tracks, and your weekly and allover top album lists received from [Last.fm](http://last.fm).

## Configuration values

* **title:** the box title.
* **description:** the box description.
* **total:** the number of items to display
* **username:** your Last.fm username, like in `http://www.last.fm/user/username`
* **key:** the [Last.fm API key](http://www.last.fm/api/account)
* **method:** Either `LastFMRecentTracks`, `LastFMWeeklyAlbums`, `LastFMTopAlbums`

There are no special config parameters for `LastFMRecentTracks`.

### for `LastFMWeeklyAlbums`

* **size:** the size of each album covers

### for `LastFMTopAlbums`

* **size:** the size of each album covers
* **period:** the time period over which to retrieve top albums for, either `overall`, `7day`, `3month`, `6month`, `12month`

## Template keys

_TODO_