# Usage

All methods return dictionaries representing the json objects described
by the official [Riot API](https://developer.riotgames.com/api-methods/). Any error (e.g. 404) that are known to the
service are returned as custom objects (error_404, error_500, ...),
for you to deal with however you like. Any other HTTP errors that are
not known returns of the API are raised as exceptions as in the Requests
API.

Default region of this application is EUW, but that can be changed during
initialization.

```Python

from riot_observer import RiotObserver

w = RiotObserver('<your-api-key>')

# check if we have API calls remaining
print(w.can_make_request())

# Get summoner's infos
a_guy = w.get_summoner_by_name(summoner_name='Puchi Otaku')
print(a_guy)

# Get summoner's ranked matches
ranked_games = w.get_matchlist(account_id=a_guy['accountId'])
print(ranked_games)

# all static methods are prefaced with 'static'
# static requests do not count against your request limit
# but at the same time, they don't change often...
static_champ_list = w.static_get_champion_list()
print(static_champ_list)

# import constants like region codes, or game constants
from riot_observer import constants as c

# request data from NA
creator = w.get_summoner_b(summoner_name='pseudonym117', region=c.NORTH_AMERICA)
print(creator)

# create watcher with NA as its default region
na = RiotObserver('<your-api-key>', default_region=c.NORTH_AMERICA)

# proper way to send names with spaces is to remove them,
still works with spaces though (the wrapper includes a sanitize function)
xpeke = w.get_summoner(name='fnaticxmid')
print(xpeke)

# Error checking requires importing LoLException as well as any errors you wish to check for.
# For Riot's API, the 404 status code indicates that the requested data wasn't found and
# should be expected to occur in normal operation, as in the case of a an invalid summoner name,
# match ID, etc.
# The 429 status code indicates that the user has sent too many requests
# in a given amount of time ("rate limiting").

from riot_observer import LoLException
from riot_observer.observer import error_404, error_429

try:
  response = w.get_summoner_by_name('a dude')
except LoLException as e:
  if e == error_429:
      print('We should retry in {} seconds.'.format(e.headers['Retry-After']))
  elif e == error_404:
      print('Summoner not found.')

```