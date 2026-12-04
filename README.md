# 39th War Room

A Tampermonkey userscript for Torn, for members of the 39th factions only.

It opens from a **39th War Room** bar on your own faction page, under Torn's war list, and stays open as you move around Torn until you close it.

Press **Own window** in its header to move it into a small browser window of its own. That window never changes page, so War Room stays up, without reloading, while you play Torn in your main window.

## What it shows

- Enemy members by status, with hospital and jail timers that follow Torn's clock
- **Out of hospital next**: everyone in a Torn hospital, soonest out first
- Both chains, the war score and the target, with the war's mode and special rules
- Dibs from the 39th site, with your dibs limit, a timer on every dib, and **R** to refresh one you hold
- Battle stats from the site's spies, Battle Stats Predictor, or 39th's estimates; build type (tank, glass cannon and so on); fair fight with a matchup rating; tap a stat for the breakdown
- Filters for stats range, build, matchup and activity
- Targets assigned to you, and who has revives on
- A warning before you attack a target someone else has dibbed: the first click warns, a second click goes ahead
- Chain save: in the last minute of our chain, the easiest free target is picked out with an Attack button
- Alerts: a dibbed target leaving hospital, several enemies leaving hospital early (push warning), and an optional chain-timeout alert

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. Open the [install link](https://raw.githubusercontent.com/Eaglewing91/39th-War-Room/main/39th-War-Room.user.js) and let Tampermonkey install it. Tampermonkey will offer new versions from here.
3. On your faction page, press **39th War Room**, press **Key**, and save a Torn API key. A **Public** key is enough.
4. Press **Site**, then **Turn on**, to use the 39th site. You must be logged in to [ultimata.net](https://ultimata.net/) in the same browser.

Built for desktop browsers with Tampermonkey. Torn PDA is not supported.

## Terms of use

You have to agree to these in the **Key** box before your key is used.

| | |
|---|---|
| Data Storage | Only locally: your key, settings and the last reading (under a minute). Dibs you place are kept by 39th for the war. |
| Data Sharing | Faction: your dibs are shown to your faction on 39th. |
| Purpose of Use | Competitive advantage: ranked war status, dibs and targets. |
| Key Storage & Sharing | Stored / Shared with other services: kept on this device and sent to [39th](https://39th.online/) for dibs, your targets and stat estimates. 39th says it checks the key with Torn and does not save it. |
| Key Access Level | Public. |

Optional: [Battle Stats Predictor](https://www.torn.com/forums.php#/p=threads&f=67&t=16290324) by TDup. Its saved figures on your device are read; no request is made for them.

## Torn scripting rules

- Torn requests are API only (`api.torn.com`), capped at 40 calls a minute. No requests to Torn pages, no scripted clicks.
- The faction page is read only to place the button. Attack links are ordinary links you click yourself.
- 39th factions only: your faction is read through the Torn API and checked on your device. For any other faction the script stops.

For staff review:

- With **Site** on, the script uses the 39th script API at 39th.online with your key (no cookies): your war and targets about once a minute, stat estimates once per war, and the dibs list every 2 seconds. A dib is one request per press; **R** is two (release, then take again).
- It also reads the war data from ultimata.net every second using your browser's own login there, for statuses and spies. If you are not logged in, statuses come from the Torn API instead.

## Status

Tested against mocked data only so far, not in a live war.

## Author

Eaglewing [571041]. Licence: GPL-3.0-or-later.
