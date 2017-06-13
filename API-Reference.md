## Champion API
Retrieve champions infos
#### Get all champions
```Python
get_all_champions(region=None, free_to_play=False)
```
Parameters:
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)
- free_to_play(_Optional[bool]_), filter to return only free to play champions.

Return values: [GET_getChampions](https://developer.riotgames.com/api-methods/#champion-v3/GET_getChampions)
#### Get a champion
```Python
get_champion(champion_id, region=None)
```
Parameters:
- champion_id(_Required[str]_), set the champion id.
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)

Return values: [GET_getChampionsById](https://developer.riotgames.com/api-methods/#champion-v3/GET_getChampionsById)


## Spectator API
Retrieve games infos
#### Get current game
```Python
get_current_game(summoner_id, region=None)
```
Parameters:
- summoner_id(_Required[str]_), set the summoner id.
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)

Return values: [GET_getCurrentGameInfoBySummoner](https://developer.riotgames.com/api-methods/#spectator-v3/GET_getCurrentGameInfoBySummoner)
#### Get featured games
```Python
get_featured_games(region=None)
```
Parameters:
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)

Return values: [GET_getFeaturedGames](https://developer.riotgames.com/api-methods/#spectator-v3/GET_getFeaturedGames)

## Match API
Retrieve matches infos
#### Get match
```Python
get_match(match_id, region=None)
```
Parameters:
- match_id(_Required[str]_), set the match id.
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)

Return values: [GET_getMatch](https://developer.riotgames.com/api-methods/#match-v3/GET_getMatch)

#### Get matchlist
```Python
get_matchlist(account_id,
              region=None,
              queue_ids=None,
              begin_time=None,
              end_index=None,
              season_ids=None,
              champion_ids=None,
              begin_index=None,
              end_time=None)
```
Parameters:
- account_id(_Required[str]_), set the account id.
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)
- queue_ids(_Optional[str]_), set of queue IDs for which to filtering matchlist.
- begin_time(_Optional[str]_), the begin time to use for filtering matchlist specified as epoch milliseconds.
- end_index(_Optional[str]_), the end index to use for filtering matchlist.
- season_ids(_Optional[str]_), set of season IDs for which to filtering matchlist.
- champion_ids(_Optional[str]_), set of champion IDs for which to filtering matchlist.
- begin_index(_Optional[str]_), the begin index to use for filtering matchlist.
- end_time(_Optional[str]_), the end time to use for filtering matchlist specified as epoch milliseconds.

Return values: [GET_getMatchlist](https://developer.riotgames.com/api-methods/#match-v3/GET_getMatchlist)
#### Get recent matchlist
```Python
get_recent_matchlist(account_id, region=None)
```
Parameters:
- account_id(_Required[str]_), set the account id.
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)

Return values: [GET_getRecentMatchlist](https://developer.riotgames.com/api-methods/#match-v3/GET_getRecentMatchlist)
#### Get match timeline
```Python
get_timeline(match_id, region=None)
```
Parameters:
- match_id(_Required[str]_), set the match id.
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)

Return values: [GET_getMatchTimeline](https://developer.riotgames.com/api-methods/#match-v3/GET_getMatchTimeline)
#### Get match with tournament code
```Python
get_matches_tournament(tournament_code, region=None)
```
Parameters:
- tournament_code(_Required[str]_), the tournament code.
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)

Return values: [GET_getMatchIdsByTournamentCode](https://developer.riotgames.com/api-methods/#match-v3/GET_getMatchIdsByTournamentCode)
#### Get match with tournament code and match id
```Python
get_match_tournament(match_id, tournament_code, region=None)
```
Parameters:
- match_id(_Required[str]_), set the match id.
- tournament_code(_Required[str]_), the tournament code.
- region(_Optional[str]_), set your regional endpoint. [Regional endpoints list](#regional-endpoints)

Return values: [GET_getMatchByTournamentCode](https://developer.riotgames.com/api-methods/#match-v3/GET_getMatchByTournamentCode)

## League API

## Lol-static-data API

## Lol-status API

## Summoner API

## Regional endpoints
