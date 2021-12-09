`uid` - inner user identifier in the service (usually numeric or hash)

`username` - username extracted (may be different with the given in letters case)

`fullname` - first and last name of user

`image` - user's avatar

`image_bg` - background of user's profile (actual for twitter-like services)

`follower_count` - number of users the user is following (not friends!)

`following_count` - number of users following the user (subscribers)

`gender` - TBD acceptable values, now can be `f`, `male`, etc.

`created_at` - the time of account registration

`url` - link to user's site, social network account, etc.; if there are a lot of urls or certain social networks labels, it's recommended to use `links` and specified field names like `twitter_username`, `twitter_url`

`links` - list of links to user's sites, social networks accounts, etc.

`location` - location of the user