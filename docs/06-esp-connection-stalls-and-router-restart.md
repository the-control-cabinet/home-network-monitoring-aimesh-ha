# 06 · ESP Connection Stalls and a Router Restart (22-26 Nov 2026)

[← Back to README](../README.md)

**Status: open; network side largely ruled out for the short drops.**

## What was seen
- **Short drops (1-2 s):** ESPHome boards' Home Assistant connections closing and reopening many times a day. Worst on the boiler plant board (up to ~2.3 an hour); Bluetooth proxies showed the same "connection reset by peer" at some of the same moments (23 Nov 17:14-17:28). No board rebooted.
- **One long drop (~3 min, 22 Nov 22:39):** the router's uptime sensor showed it had **restarted by itself** at ~22:37. The cause is unknown because the log is cleared on restart.

## What the router data showed
- **Router log, 23 Nov 02:22-17:47:** no Wi-Fi event (disconnect, roam, deauthentication or channel change) at any drop time. The links stayed up; traffic stalled.
- **Signal:** the plant board sits at −29 dBm on one access point throughout (BSSID logged on the board), so not coverage.
- **Manual restart (25 Nov ~19:47):** the only time the plant board's Wi-Fi counter moved (one Wi-Fi drop plus three API drops), as expected. Other devices on the network went offline for the same ~5 minutes.

## Where it stands
- The short drops are being solved on the device side: on-board counters show API drops with no Wi-Fi drops, Wi-Fi power saving off made no difference, and steady traffic (sensors publishing every 2 s) cut them from ~2.3 to ~0.4 an hour ([plant monitoring, doc 19](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/19-control-room-esp-api-drops.md)).
- **Router restart:** watched with the uptime sensor. If it repeats: check for a firmware update and send the log to a remote syslog so the lead-up survives a restart.

## Lessons
- **Separate link drops from session drops.** A board can stay associated at a strong signal while its application connection stalls; count the two separately before blaming the Wi-Fi.
- **An uptime sensor is a cheap restart detector** when the device's own log doesn't survive a reboot.

## Update (29 Nov-1 Dec 2026): the stalls weren't the network
- **Plant board:** the session drops traced to Home Assistant freezing (an Android TV/ADB integration) and to the board sending ~7 messages a second. Disabling the integration and cutting the traffic took the drops down ~96 % ([plant doc 19](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/19-control-room-esp-api-drops.md#verdict-and-tidy-build-29-nov-1-dec-2026)). The Wi-Fi link never dropped. The lesson above held: count link drops and session drops separately.
- **Binding a client to a node:** to move a mains smoke/CO alarm off the main router, it was bound to the nearest node from the router's client list. It showed a weak-signal warning and didn't move, so the binding was removed. The alarm's real problem was its setup, not the node ([security baseline doc 01](https://github.com/the-control-cabinet/smart-home-security-baseline/blob/main/docs/01-life-safety-alarm-paths.md)). **Lesson:** binding forces a node, not a better link. Check the device itself before steering it.
- **Unknown clients:** a client with a *locally administered* MAC (second hex digit 2, 6, A or E) is almost always a phone, tablet or laptop using a private Wi-Fi address, not a new device. Identify it by when it appears and leaves, or by turning private addressing off on the household's devices one at a time.
