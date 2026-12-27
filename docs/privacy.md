# Data and privacy

[Gallery](../README.md) · [First night guide](first-night.md) · [Data credits](../credits/Credits.txt)

## What stays on the Mac

The bundled demo works offline. Local GP imports, plans and drawn paths are session data. Your place is used for one session unless you choose **Remember this place on this Mac**. ORBIT does not send any of this to a server. It uses no analytics SDK, asks for no location permission and requires no account.

A remembered place is one record in the app's private folder: a city name, or the latitude and longitude of a custom point. The folder is marked to be excluded from backups. The file is not separately encrypted. **Forget saved place** deletes it. No location history is kept.

The app saves interface and language preferences, first-run status, refresh preferences, the last check time and a brief update status. Validated public orbital data can be cached in the app's local container. ORBIT can reuse that cache while it covers the current time. Restoring the bundled replay pauses auto-refresh and switches to the demo for this session.

## Optional network access

A check requests public orbital elements over HTTPS from the [CelesTrak](https://celestrak.org/NORAD/documentation/gp-data-formats.php) Active or Visual group or from [SatNOGS DB](https://db.satnogs.org/about/). **Automatic** tries CelesTrak Active, SatNOGS, then CelesTrak Visual and stops at the first valid catalog, so one check can reach both providers. Choosing a source limits requests to that source. You confirm a change of source before it replaces your catalog. The request asks for the same public list for every site. The service receives normal network information including your IP address and an app user agent. The client uses an ephemeral session, disables cookies and declines redirects.

Automatic checks start off. Checks normally wait at least two hours per source. If the server sends no response, you can retry manually after 15 minutes. Automatic replacement is deferred for a local import, an existing plan or an active replay. Errors stop automatic checks.

If the service declines access, ORBIT keeps the current catalog. Use the offline replay or a recent GP JSON file you already have. Avoid repeated requests.

## Local files and sharing

- A single active GP JSON file larger than 2 MB and up to 24 MB is filtered locally to a recent subset of 1,001–1,536 low-orbit satellites. Expired or incomplete sets can be rejected.
- Smaller imports support up to four files of 2 MB each, with up to 2,048 unique low-orbit objects and a maximum 21-hour spread in element epochs.
- The app can read or write files you choose through macOS dialogs. Review exported calendars, images and movies before sharing. Times, sky geometry and object identifiers can reveal context even when coordinates are omitted.
- Public screenshots use built-in observing sites and selected simulation times. The gallery contains no user desktop captures, personal sites or imported private tracks.
