## Notifications
There are 2 notifiers currently instantiated within the module.
All of the notifier types are subclasses of the [Notifications](https://github.com/MaterialEyes/exsclaim2.0/blob/main/exsclaim/notifications.py#L14) abstract class.
Instantiating a notifier involves 2 abstract methods, `from_json(json:dict)` which can create the notifier using a JSON configuration passed into the search query.
The second method is the `notify(data: dict | str, name: str)` which will be called to actually notify the user.
The data is the message, either a JSON-based dictionary or a string message.
The name is the name passed into the search query, which helps if the user has multiple concurrent runs.

The notifications are added within the `notifications` key within the search dictionary.
Each key within the notifications section is the same as the `json_name` property within the class.
Each value for each notification type is a list of repeated objects.

## NTFY
[NTFY](https://ntfy.sh/) is a HTTP-based pub-sub notification service.

The NTFY notifier can push a notification to the specified server, which will then notify each device that is subscribed to that topic.

### Configuration
The only required key in the NTFY config is the `url` that the notification will be pushed to.
Other configuration values are:
- `access_token`: The [access token](https://docs.ntfy.sh/publish/?h=bearer#access-tokens) is a value that allows the notification to be sent to password-controlled topics. The way to create an access key can be found within the [NTFY documentation](https://docs.ntfy.sh/publish/?h=bearer#authentication). The access token shown in the example below comes directly from the NTFY docs.
- `priority`: The [priority](https://docs.ntfy.sh/subscribe/phone/?h=priority#message-priority) defines how urgently devices will notify you about the notification. The allowed values are `[1,5]` and the default is 3.

```json
{
	"notifications": {
		"ntfy": [
		  {
				"url": "https://ntfy.sh/exsclaim",
				"priority": 4,
				"access_token": "tk_AgQdq7mVBoFD37zQVN29RhuMzNIz2"
		  },
		  {
				"url": "https://ntfy.sh/topic-2"
		  }
		]
	}
}
```

## Email
The email notifier will notify users by email when their run has finished. The service has not been fully implemented yet, but the configuration specified here will be compatible with the actual release.

### Configuration
The configuration for emails is just a list of emails.

```json
{
	"notifications": {
		"email": [
		  "developers@materialeyes.org",
			"myemailhere@example.org"
		]
	}
}
```

## Custom Notification Services
If you want to add your own custom Notification service that can be accessed within the [Pipeline](/Running-the-EXSCLAIM-Pipeline.md), you can create a child class of Notifications before the pipeline will be called.
Any subclasses, predefined in the module or in external code, will be examined when the Pipeline starts to run thanks to the `Notification.__subclasses__()` method.