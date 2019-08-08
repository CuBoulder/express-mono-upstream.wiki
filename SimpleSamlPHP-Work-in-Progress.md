How to keep the ball rolling on the simplesaml stuff:

Pantheon Dashboard for site: https://dashboard.pantheon.io/sites/48537e04-daae-49a7-9005-efc1903ec49d

I'm trying to add SSO to the following site:
http://dev-saml-0.pantheonsite.io/

Note: You will get an Error screen when you log into this screen, but this is expected, go to any other page on the site and you should be logged in.

You can follow the lando documentation on how to get the saml-0 site running locally but it's probably easier to use Git and develop on the dev branch on pantheon directly. 

You can clone the dev repo with `git clone ssh://codeserver.dev.48537e04-daae-49a7-9005-efc1903ec49d@codeserver.dev.48537e04-daae-49a7-9005-efc1903ec49d.drush.in:2222/~/repository.git saml-0`

I've enabled the simplesamlphp module and it's config can be found here: http://dev-saml-0.pantheonsite.io/admin/config/people/simplesamlphp_auth


I'm following this guide to get things setup: https://pantheon.io/docs/shibboleth-sso
- The changes to `private/simplesamlphp-1.17.2/config/config.php` have been made already
- The additional config to `settings.php` has also been done

Currently I'm getting a stale request site when you go to http://http://dev-saml-0.pantheonsite.io/saml_login, Kevin foote noted that he saw some metadata config amiss, which I suspect is https://github.com/CuBoulder/express-mono-upstream/blob/master/private/simplesamlphp-1.17.2/metadata/shib13-idp-remote.php, but would be a different file in the metadata directory.

I am also not sure if these attributes are needed or are correct, I just copied them from a different saml config in our codebase https://github.com/CuBoulder/express-mono-upstream/blob/master/private/simplesamlphp-1.17.2/config/authsources.php#L45

In case you get locked out of the site or something explodes, use the latest backup to restore the site on the pantheon dashboard.

Links:
  - Drupal Module: https://www.drupal.org/project/simplesamlphp_auth
  - https://dev-saml-0.pantheonsite.io/simplesaml/



Sidenotes:
We need to enable simplesamlphp permissions for the developer role in the module we manage permissions in