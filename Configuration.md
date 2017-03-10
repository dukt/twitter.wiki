The Twitter plugin comes with a bunch of config settings that give you control over various aspects of its behavior.

## cacheDuration
The amount of time cache should last.

See [http://www.php.net/manual/en/dateinterval.construct.php](http://www.php.net/manual/en/dateinterval.construct.php)

    'cacheDuration' => 'PT10M',

## enableCache
Whether request to APIs should be cached or not

    'enableCache' => true,

## oauthConsumerKey
The OAuth consumer key.

    'oauthConsumerKey' => null,

## oauthConsumerSecret
The OAuth consumer secret.