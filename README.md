# youtube frontend fork

Notes and a sample config for my fork of Invidious, an open source front-end for YouTube that is more private. I changed some default settings and some interface text in the fork.

I lost my original files, so this repo does not have the fork code. It only has notes and a sample config written from the official docs.

## what is in here

| file | what |
|---|---|
| docs/invidious-fork.md | install, config and where changes are made |
| config/invidious-config.sample.yml | sample config with placeholders |

## how it works

Invidious runs on your own machine or server and shows YouTube videos without the usual tracking. It needs a PostgreSQL database. It can be installed with docker or by compiling it with Crystal. The steps are in the official docs at https://docs.invidious.io/installation/

Default settings for new users are set in config.yml. Text changes in the interface need the source code and a new build.

## limits

- The sample config was not run. It follows the example file from the Invidious repo.
- I do not remember which settings or which text I changed, or which install method I used.
- The fork code itself is not in this repo.
- YouTube sometimes blocks Invidious instances, so it can stop working.
