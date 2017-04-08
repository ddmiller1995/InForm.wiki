Django uses Python's built in logging system.

To add logging to your Django code, read through the [Django logging docs](https://docs.djangoproject.com/en/1.11/topics/logging/).

## How to add logging to your code

```python
import logging
logger = logging.getLogger(__name__)

logger.error('An error happened here')
```

## What the different levels of logging are

* DEBUG: Low level system information for debugging purposes
* INFO: General system information
* WARNING: Information describing a minor problem that has occurred.
* ERROR: Information describing a major problem that has occurred.
* CRITICAL: Information describing a critical problem that has occurred.

## Our logging setup

* We have two handlers set up for logging anything in the api.MODULE python namespace (e.g. api.views).
  * Anything level WARNING or above (WARNING, ERROR, CRITICAL) gets logged to log.txt in the src\ directory
    * This handler will be used for production
  * Anything INFO or above (everything except for DEBUG) gets logged to the console where the Django server is running
    * This handlers will be removed for production
    * If you want to add DEBUG statements and you want to see them in the console, you can lower the level of the console handler in settings.py