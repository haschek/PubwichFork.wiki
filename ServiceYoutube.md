# YouTube service class

The YouTube service shows liked and uploaded videos from a [YouTube](http://youtube.com/) account. It is a child class of the [Feed service](ServiceFeed), used to simplify configuration.

## Configuration values

* **username:** username of the YouTube account, as in `http://youtube.com/user/username`
* **list:** either `uploads` or `favorites`

... and the [basic configuration for all services](Services).

### Example configuration

    $youtube_videos = array(
        'Youtube', 'youtube_uploads', array(
            'list' => 'uploads',
            'username' => 'BeastieBoys',
            'total' => 3,
            'title' => 'Youtube',
            'description' => 'recent Beastie Boys videos'
        )
    );

## Template keys

As the YouTube sevice extends the Feed service, you can use all [Feed service](ServiceFeed) keys.