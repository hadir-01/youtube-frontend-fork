# invidious fork

Invidious is an open source front-end for YouTube. I forked it and changed some default settings and some text in the interface. I do not remember which settings or which text, so this doc shows where such changes are made.

## install

The official docs have two ways. Both are in https://docs.invidious.io/installation/

1. docker, with the `docker-compose.yml` from the install page
2. manual, with Crystal and PostgreSQL

I do not remember which one I used. The docs say manual compile needs at least 2 GB of RAM, so docker is easier on a small machine.

## config

Copy the example config and edit it:

```
cp config/config.example.yml config/config.yml
```

`config/invidious-config.sample.yml` in this repo shows the parts that matter. Things to know:

| key | note |
|---|---|
| hmac_key | must be changed to a random string |
| db | database user, password, host and name |
| check_tables | true makes invidious create the tables |
| domain, https_only | set these if it is behind a domain |
| default_user_preferences | defaults for new users, like locale, region and dark mode |

The docs also mention an Invidious companion service. See the install page for it.

## changes in the fork

| type | where |
|---|---|
| default settings | config.yml under default_user_preferences |
| interface text | the language files and the templates in the source code |

Default settings can be changed in the config without touching the code. Text changes need the project to be built again.

## limits

- The sample config was not run. It follows the example file from the Invidious repo.
- Public instances of Invidious get blocked by YouTube sometimes, so a self-hosted one can stop working too. Check the Invidious docs for what to do.
