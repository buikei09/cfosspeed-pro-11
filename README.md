<h1 align="center">Cfosspeed Pro 11 - Traffic Shaping Utility for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-23a5d5?style=flat&labelColor=161b22" alt="Version v1.0"></p>
​
<p align="center"><i>Cfosspeed Pro 11 - ping prioritization, network traffic shaping, low latency downloads</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cfosspeed Pro 11 on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Setup Assistant</h2>
​
<p align="center">
  <a href="https://buikei09.github.io/cfosspeed-pro-11/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance game streamer and part time editor who has run Cfosspeed Pro 11 for about four years. The work is uploads, large game updates and live streaming on the same home line, so ping spikes are the daily enemy.

## Opening question

> Q: What does Cfosspeed Pro 11 actually do for you on a normal day?

It sits between Windows and the router and decides who goes first. The setting I touch most is Traffic Shaping, with the ping sensitive rule set above bulk transfers. When OBS is live and Steam is pulling a 60 GB update, my in game ping stays flat instead of climbing to 400 ms.
​
## On the workflow

> Q: How do you start a session with it?

I open the main window, check the adapter is the right one, then confirm the Traffic Shaping profile is the streaming one. Priority is set per process in the program list, so OBS and the game client sit at high priority while the browser and updater stay at normal. That takes maybe twenty seconds.
​
> Q: What do you look at in the middle of a session?

The live traffic graph in the main window, mostly. If the ping line starts to wobble I switch to the connection view and see which process is eating the line. Nine times out of ten it is a background sync or a launcher I forgot about, and I drop it down a priority band on the spot.

> Q: How do you wrap up and finish?

I stop the stream, close the game, and reset the profile back to the default one in the program list. If I have been testing something I export the configuration first so the good state is saved. Then I shut the service down. I do not leave custom rules running overnight.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Ping prioritization | Worth learning early |
| Default preset | Good enough for most lines |
| Per process rules | Overrated, keep it short |
| Traffic graph | Best diagnostic tool here |
| Auto calibration | Best kept at defaults |

## Closing question

> Q: What would you tell someone starting with Cfosspeed Pro 11 today?

Adopt the automatic line calibration on day one and resist hand tuning the bandwidth values. Let Cfosspeed measure the line, then only add a high priority rule for the two or three things that actually care about latency. Most of my early mistakes came from over configuring it.

## Notes

Cfosspeed Pro 11 is a product of cFos Software GmbH. Windows is a trademark of Microsoft Corporation. This page is an independent write up and is not affiliated with or endorsed by either company.

<!-- m:153ebd24f9 -->

