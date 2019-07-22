# Steps to Enable redis on express sites:

1) Enable the Redis cache server with: 
	```
	redis:enable <site>
	```

    _It may take a couple minutes for the Redis server to come online._

2) Add the following to settings.php

	```php
	// All Pantheon Environments.
	if (defined('PANTHEON_ENVIRONMENT')) {
	  // Use Redis for caching.
	  $conf['redis_client_interface'] = 'PhpRedis';

	  // Point Drupal to the location of the Redis plugin.
	  $conf['cache_backends'][] = 'profiles/express/modules/contrib/redis/redis.autoload.inc';
	  // If you've installed your plugin in a contrib directory, use this line instead:
	  // $conf['cache_backends'][] = 'sites/all/modules/contrib/redis/redis.autoload.inc';

	  $conf['cache_default_class'] = 'Redis_CacheCompressed';
	  $conf['cache_prefix'] = array('default' => 'pantheon-redis');

	  // Do not use Redis for cache_form (no performance difference).
	  $conf['cache_class_cache_form'] = 'DrupalDatabaseCache';

	  // Use Redis for Drupal locks (semaphore).
	  $conf['lock_inc'] = 'profiles/express/modules/contrib/redis/redis.lock.inc';
	  // Or if you've installed the redis module in a contrib subdirectory, use:
	  // $conf['lock_inc'] = 'sites/all/modules/contrib/redis/redis.lock.inc';

	}
	```
3) Use terminus and run the following command to enable the redis module
	```
	terminus remote:drush <site>.<env> -- en redis -y
	```
	
More info and troubleshooting [pantheon docs on redis](https://pantheon.io/docs/redis/)