# Instagram service class

The Instagram service aggregates the recent media from a [Instagram](https://instagram.com/) user profile.

## Configuration values

* **username:** your Instagram username
* **client_id:** the id string of [your Instagram client](https://instagram.com/developer/clients/manage/) (it's easy to register one)

... and the [basic configuration for all services](SocialWebServices).


### Example configuration

	$instagram = array(
	    'Instagram', 'instagram', array(
			'username' => 'username', // from https://instagram.com/username/
			'client_id' => 'xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx', // https://instagram.com/developer/clients/register/
			'total' => 8,
			'title' => 'Instagram',
			'description' => 'recent media'
		)
	);

## Template keys

* **date:** info about publishing time
* **title:** given media title (first line of the media description)
* **link:** URL of the Instagram page of the media
* **thumbnail:** URL of the preview thumbnail
* **description:** the full media description

### Example template

    <li>
        <a title="{{{title}}}" href="{{{link}}}">
            <img src="{{{thumbnail}}}" alt="{{{title}}}" height="75" />
        </a>
    </li>

