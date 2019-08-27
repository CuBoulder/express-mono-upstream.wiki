A workaround until we have SSO working.

You'll have to be a member of the University of Colorado Boulder Pantheon Organization to have access to any Pantheon hosted site

To login into a site follow these steps:


- [Install Terminus](https://pantheon.io/docs/terminus/install)
	- Authenticate with a token

- Run the following terminus command

	```bash
	terminus aliases
	```


- Authenticate into the redis enabled version of the business site with:
	```bash
	drush @pantheon.redis-business.dev uli IDENTIKEY
	```

- Authenticate into the no redis version of the business site with:
	```bash
	drush @pantheon.redis-business.no uli IDENTIKEY
	```

_Also note that only those that currently exist on those sites as users can use drush uli to authenticate and user 1 is blocked_
