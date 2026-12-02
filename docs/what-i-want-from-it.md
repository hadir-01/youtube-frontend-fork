# what I want from it

The list of things I wanted from a YouTube front-end, and for each one: does stock Invidious already do it, what would have to change, and where I actually built it.

Short version: **none of these are built in this repo.** This repo only has notes. The ones I did build are in a separate Android app (see the end).

Sources for the Invidious column: the example config (`config/config.example.yml`), the README feature list and the API docs at https://docs.invidious.io/api/. I did not run Invidious to check any of this.

## the list

| what I want | stock Invidious | what a change would take |
|---|---|---|
| Blue dark theme | `dark_mode` can be `dark`, `light` or `auto`. No blue palette option that I found. | CSS and template change in the source. |
| Comments behind a button, not further down the page | Shows YouTube comments on the video page. The `comments` default can be `youtube`, `reddit` or off. | Template, CSS and a little JavaScript. |
| Like / dislike saved only on my device, with lists | The API returns `likeCount` and `dislikeCount` as numbers. I found no per-user like button in the docs. | New table in PostgreSQL, buttons, a list page. Real code. |
| Search filter for new or old videos (a week, two months) | The API search takes `date=hour\|today\|week\|month\|year`. Nothing for "two months" or "older than". | Filter results by upload date after fetching them, or add custom spans in the source. |
| Open age-restricted videos | The docs I read do not mention age-restricted videos at all. Account and cookie options exist, see below. | Unknown. I could not confirm a way without a signed-in account. |
| Get past the VPN "confirm you're not a bot" check | No dedicated switch. See the next section. | Depends on the instance. |
| Subscriptions without a Google account | Yes, README lists it. | none |
| Audio-only with background play | Yes, README lists it. | none |
| SponsorBlock | Not in the README feature list. | Not checked. |
| Download button | Not in the README feature list. | Not checked. |

## the bot check, and what the config offers

Options in the example config that have to do with being blocked or rate limited:

| key | what it does |
|---|---|
| `invidious_companion` and `invidious_companion_key` | the companion service; the key is mandatory once it is on |
| `cookies` | extra cookies sent with YouTube requests |
| `http_proxy` | route outgoing requests through a proxy (it does not cover video streams, those go through companion) |
| `force_resolve` | `ipv4` or `ipv6`; the config says it may help with rate limiting |
| `disable_abusable_api` | turns off `/api/v1/videos`, `/api/v1/clips` and `/api/v1/transcripts` |

Nothing in there is a guarantee. When YouTube blocks the server's address, the instance stops working until that changes.

## note for anyone using a public instance as a backup

`disable_abusable_api: true` removes `/api/v1/videos`, which is the endpoint other apps use to get a video's streams. Public instances are allowed to switch it off, and some probably do. Running your own instance, with that key left at `false` and registration closed, is the dependable way to have a backup that works. The API docs list only a `region` parameter for that endpoint, so check what your instance answers before relying on anything else.

## where I built these

The Android app [my-youtube](https://github.com/hadir-01/my-youtube) (a fork of PipePipe, not of Invidious) has: the blue dark theme, a comments button with a pull-up panel, local likes and dislikes with lists, an upload date filter with custom spans, and backup servers that ask Piped and Invidious when YouTube refuses a video. It is a separate repo (private at the moment, so the link only opens for me). Its own docs list what works and what does not, including that age-restricted videos may still fail.

If I ever rebuild the Invidious fork itself, the table above is the to-do list.
