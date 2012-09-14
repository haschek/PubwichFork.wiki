# IdenticaFeed service class

The IdenticaFeed service aggregates activity streams as feeds from [Identi.ca](http://identi.ca/), for users, for tags, for tags of users, and the whole Identica update feed of all users.

## Configuration values

* **username:** name of user, like in `http://identi.ca/username`
* **tag:** name of tag

... and the [basic configuration for all services](SocialWebServices).

Both values are optional, you can configure either `username` or `tag`, both, or nothing. You will get the user feed, the tag feed, tag filtered user feed, or all updates from Identi.ca.

### Example configuration

	$identica_status_pf = array(
	        'IdenticaFeed', 'feed_status_pf', array(
			'username' => 'haschek',
			'tag' => 'PubwichFork',
			'total' => 5,
			'title' => 'Statuses',
			'description' => 'from Identi.ca',
			'cache_limit' => 60 * 60 * 4
		)
	);

## Template keys

* **text:** the original text withouth any links
* **status:** the text with link replacements for @username, #hashtag, !group and URL strings
* **link:** permanent URL of the status message
* **date:** date of the status message
* **user_name:** user shortname, like in `http://identi.ca/shortname`
* **user_link:** permanent URL of the user

Additionally you can use [all template keys of the Feed service](ServiceFeed) because IdentiaFeed is built as an sub service.