# PubwichFork Services

Pubwich aggregates and integrates data from Social Web and Media Services (e.g. Atom/RSS feeds or Twitter streams) via single service classes, currently those services can be classified by:

* **PubwichFork supported:** services which are officially supported by PublichFork
* **PubwichFork legacy:** services which were originally introduced by Pubwich and successfully tested with PubwichFork
* **PubwichFork untested:** services supported by Pubwich but currently not tested with PubwichFork _(but probably working, please add bug reports if not)_

A list of all service classes can be found at the end of this document.

## Basic configuration

* **title:** title of the rendered service box
* **description:** description of the service box, in the default template it is used as sub title
* **total:** number of items to display
* **cache_limit:** number of seconds cache will stay valid for this service

Beside that you need the service class name and an ID to configure service usages:

    $feed_rss = array(
        'Feed', // service class name
        'feed_rss', // service id
        array(
            // service configuration
            'title' => 'Polly Blog Stew',
            'description' => 'Beastie Boys Fanblog',
            'url' => 'http://pollyblogstew.diving-robot.de/feed/',
            'contenttype' => 'application/rss+xml',
            'link' => 'http://pollyblogstew.diving-robot.de/',
            'cache_limit' => 12 * 60 * 60, // 12h
            'total' => 3,
        )
    );

## List of usable Services

Please use the [original Pubwich documentation](https://github.com/remiprev/pubwich#readme) for services marked with _TODO_. Feel free to extend service descriptions here yourself.

### PubwichFork supported

* [Atom & RSS feeds](ServiceFeed)
* [Delicious](ServiceDelicious)
* [Github](ServiceGithub)
* [Identi.ca](ServiceIdenticaFeed)
* [Last.fm](ServiceLastfm)
* [Twitter](ServiceTwitter)
* [Vimeo](ServiceVimeo)
* [YouTube](ServiceYoutube)

### PubwichFork legacy

* [Flickr](ServiceFlickr)
* [Text](ServiceText) - _TODO_

### PubwichFork untested

* [Dribbble](ServiceDribbble) - _TODO_
* [Facebook](ServiceFacebook) - _TODO_
* [Foursquare](ServiceFoursquare) - _TODO_
* [Goodreads](ServiceGoodreads) - _TODO_
* [Gowalla](ServiceGowalla) - _TODO_
* [Instapaper](ServiceInstapaper) - _TODO_
* [Pinboard](ServicePinboard) - _TODO_
* [Readernaut](ServiceReadernaut) - _TODO_
* [Readitlater](ServiceReaditlater) - _TODO_
* [Reddit](ServiceReddit) - _TODO_
* [Slideshare](ServiceSlideshare) - _TODO_
* [Status.net](ServiceStatusnet) - _TODO_
