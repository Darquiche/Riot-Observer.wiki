![Riot-Observer-Banner](http://i.imgur.com/ncuilaW.png)

## A Python wrapper for the Riot Games API for League of Legends

Riot-Observer is a light wrapper of the [Riot Games API for League of Legends](https://developer.riotgames.com/). With the release of the v3 endpoints and the [API Versioning and deprecation policy](https://developer.riotgames.com/api-versioning.html/), major part of old methods are deprecated from **7/24/17**. Based on the pseudonym117's work [RiotWatcher](https://github.com/pseudonym117/Riot-Watcher), I tried to update all
the methods. All game constants are also included in variable file. Requests are kept track of so that you can stay below your rate limit. The default rate limits are set to 10 requests every 10 seconds and 500 requests every 10 minutes (the limit for development keys). The rate limiter does not prevent you from making requests that will be blocked and cause an exception, it simply allows you to check if you request will go through.

* [API Versions](https://github.com/Darquiche/Riot-Observer/wiki/API-Versions)
* [Getting started](https://github.com/Darquiche/Riot-Observer/wiki/Getting-started)
* [Usage](https://github.com/Darquiche/Riot-Observer/wiki/Usage)
* [API Reference](https://github.com/Darquiche/Riot-Observer/wiki/API-Reference)