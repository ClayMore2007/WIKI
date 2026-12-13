---
title: "WebRTC Leak Test"
source: "https://browserleaks.com/webrtc"
author:
published:
created: 2026-12-13
description: "The WebRTC Leak Test is a critical tool for anyone using a VPN, as it leverages the WebRTC API to communicate with a STUN server and potentially reveal the user's real local and public IP addresses, even when using a VPN, proxy server, or behind a NAT. This tool can help verify whether a real public IP is being leaked."
tags:
  - "clippings"
---
JavaScript Disabled

<table><tbody><tr><td colspan="2"><h3>Your Remote IP</h3></td></tr></tbody><tbody><tr><td>IPv4 Address</td><td><a href="https://browserleaks.com/ip/171.213.153.149">171.213.153.149</a></td></tr><tr><td>IPv6 Address</td><td><a href="https://browserleaks.com/ip/240e:39d:20:66b1:7cb2:e499:c29d:5f67">240e:39d:20:66b1:7cb2:e499:c29d:5f67</a></td></tr></tbody><tbody><tr><td colspan="2"><h3>WebRTC Support Detection</h3></td></tr><tr><td>RTCPeerConnection</td><td>✔ True</td></tr><tr><td>RTCDataChannel</td><td>✔ True</td></tr><tr><td colspan="2"><h3>Your WebRTC IP</h3></td></tr><tr><td>WebRTC Leak Test</td><td>✔ No Leak</td></tr></tbody><tbody><tr><td>Local IP Address</td><td>-</td></tr><tr><td>Public IP Address</td><td>-</td></tr></tbody><tbody><tr><td colspan="2"><h3>Session Description</h3></td></tr><tr><td>SDP Log</td><td colspan="2"></td></tr><tr><td colspan="2"><h3>Media Devices</h3></td></tr><tr><td>API Support</td><td>✔ True</td></tr><tr><td>Audio Capture Permissions</td><td>? Prompt</td></tr><tr><td>Video Capture Permissions</td><td>? Prompt</td></tr><tr><td>Media Devices</td><td colspan="2">kind: <b>audioinput</b> label: n/a deviceId: n/a groupId: n/a kind: <b>videoinput</b> label: n/a deviceId: n/a groupId: n/a kind: <b>audiooutput</b> label: n/a deviceId: n/a groupId: n/a</td></tr></tbody></table>

### How to Disable WebRTC

#### WebRTC in Firefox

To disable WebRTC in Firefox:

- Type `about:config` in the address bar and press Enter.
- In the search bar, type `media.peerconnection.enabled` and double-click the preference to set its value to `false`.

#### WebRTC in Chrome

The recommended solution to limit the risk of IP leakage via WebRTC is to use the official Google extension called [WebRTC Network Limiter](https://chrome.google.com/webstore/detail/webrtc-network-limiter/npeicpdbkakmehahjeeohfdhnlpdklia), which provides a range of options with varying levels of protection.