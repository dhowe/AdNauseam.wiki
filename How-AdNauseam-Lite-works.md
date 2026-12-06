# How AdNauseam Lite works

AdNauseam Lite is a Manifest V3 version of AdNauseam, based on uBlock Origin Lite (uBO Lite), uBlock Origin's own version for MV3.

We work as a fork of uBO Lite, following its main implementation and adding on top only what is necessary to replicate, as best we can, AdNauseam's original features. This page documents only those additions, and where they differ from AdNauseam.

- For what AdNauseam does and why, see the [FAQ](https://github.com/dhowe/AdNauseam/wiki/FAQ) and [Developer FAQ](https://github.com/dhowe/AdNauseam/wiki/Developer-FAQ).
- For filter lists, filtering modes, settings and the picker, see the [uBO Lite wiki](https://github.com/uBlockOrigin/uBOL-home/wiki).

## adn-allow

For AdNauseam to collect Ads, they need to be rendered on the page, while remaining hidden.

`adn-allow` is how AdNauseam Lite allows the requests that build an Ad (scripts, frames, images, XHR) to pass, so that the Ad can be rendered, detected, collected and clicked. Cosmetic filters, including additional ones in the AdNauseam filter list, make sure it remains hidden.

AdNauseam on MV2 decides at runtime, request by request, which requests are [adn-allowed](https://github.com/dhowe/AdNauseam/wiki/Developer-FAQ#what-is-the-relationship-between-blocking-and-hiding-rules-in-ublock-and-adn). MV3 does not allow this: an extension can no longer intercept a request and decide on it in code (the blocking `webRequest` API is gone). Filtering is declarative: rules are given to the browser in advance (the `declarativeNetRequest` API, DNR), and the browser applies the highest-priority rule that matches. `adn-allow` is therefore generated at build time, shipped with the extension as a static DNR ruleset, and enabled at startup.

For each blocking rule in a list that blocks visual Ads, the build generates a mirror rule: same condition, action `allow`, a higher priority, and `resourceTypes` limited to those that carry Ads.

```json
{ "action": { "type": "block" }, "priority": 10,
  "condition": { "requestDomains": ["ads.example"] } }

{ "action": { "type": "allow" }, "priority": 20,
  "condition": { "requestDomains": ["ads.example"],
                 "resourceTypes": ["image", "media", "object", "script", "sub_frame", "xmlhttprequest"] } }
```

Not adn-allowed:

- Lists whose blocks are kept (raised to priority 30): AdNauseam filters, uBlock filters – Badware risks, Malicious URL Blocklist, AdGuard/uBO – URL Tracking Protection, Block Outsider Intrusion into LAN, EasyList – Social Widgets.
- Other resource types: `stylesheet`, `font`, `websocket`, `ping`, `main_frame`, etc.
- Regular-expression rules, which are not mirrored.
- `$important` rules, which outrank their mirror.

All other lists are mirrored, EasyPrivacy included: tracker scripts, images and XHR that uBO Lite blocks are allowed.

To better understand the priority system of uBO Lite, see the `Priority` comment in uBlock Origin's [static-net-filtering.js](https://github.com/gorhill/uBlock/blob/master/src/js/static-net-filtering.js), where the priorities are assigned, and 'Rule evaluation' in the [DNR documentation](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest), which explains how the browser picks a rule. The priorities relevant to AdNauseam Lite:

| Priority | Rule |
| --- | --- |
| 10 | Blocking rule from a mirrored list |
| 11–19 | Redirect rule (overridden where a mirror matches) |
| 20 | `adn-allow` mirror |
| 21–28 | Strict Blocking copies (see [Menu states](#menu-states)) |
| 30 | Blocking rule from a list whose blocks are kept; exception rule |
| 40 | `$important` blocking rule |

## Hiding

uBO Lite hides elements with `display:none!important`. An element hidden this way has no box on the page.

Many Ad scripts only request and render an Ad once its slot is detected on screen (lazy loading, viewability checks). A slot with no box is never detected, so with `display:none` the Ad is never rendered, and cannot be collected.

To work around this, AdNauseam Lite substitutes the following style, which keeps the slot's natural height and a real width, while leaving it invisible, out of the page flow and unclickable:

    position:absolute!important; left:0!important; right:0!important; opacity:0!important; pointer-events:none!important;

The substitution is made in the service worker, through which every hiding rule is injected. uBO Lite's content-scripts are unchanged.

## Collecting

uBO Lite's cosmetic content-scripts expose the selectors they hide. The Ad parser extracts image and text Ads from the matching elements and registers them in the vault, [as in AdNauseam on MV2](https://github.com/dhowe/AdNauseam/wiki/Developer-FAQ#how-does-adnauseam-detect-ads).

- The parser is only injected in the Optimal and Complete filtering modes. The default mode is Complete (uBO Lite: Optimal).
- Access to all sites is required at install (uBO Lite: optional).

## Clicking

Ad-visits are XMLHttpRequests, [as in AdNauseam on MV2](https://github.com/dhowe/AdNauseam/wiki/FAQ#how-does-adnauseam-click-ads). A service worker cannot issue them, so they are issued from an offscreen document. No tab or window is opened.

Visits are queued: one at a time, at least 2 seconds apart, 20-second timeout, 3 attempts.

## Menu states

| State | uBO Lite filtering mode | AdNauseam Lite |
| --- | --- | --- |
| Active (default) | Complete | Everything above |
| Strict | Complete | [Strict Blocking](https://github.com/dhowe/AdNauseam/wiki/Developer-FAQ#what-is-strict-blocking-and-when-should-i-use-it): `adn-allow` is overridden on the site |
| Disable | No filtering | Nothing |

Strict and Disable apply to a hostname and its subdomains. The lists are editable in the 'Strict-Block List' and 'Trusted sites' panes.

For strict sites, each blocking or redirect rule that `adn-allow` outranks is registered again as a dynamic rule, at priority 21–28, with a `topDomains` condition. Regular-expression rules are not included. The icon turns red.

This is not uBO Lite's 'Enable strict blocking' setting, which blocks navigation to whole pages.

## Not in AdNauseam Lite

- Do Not Track exceptions
- Blocking of incoming cookies for ad-visits and adn-allowed requests
- The 'Hide Ads', 'Click Ads', 'Block Malicious Ads' and click-probability settings: all three are always on, and every collected Ad is clicked
- Firefox

## Code

See [AdNauseam Lite for developers](https://github.com/dhowe/AdNauseam/wiki/AdNauseam-Lite-for-developers).
