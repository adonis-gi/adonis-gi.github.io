---
title: "Building a Mini-SOC in my homelab with Wazuh"
categories: [Projects, Blue Team]
tags: [wazuh, siem, homelab, proxmox, detection]
description: How I set up Wazuh on a Proxmox homelab to monitor Windows and Linux machines.
---

<!--
  DRAFT: this file lives in _drafts/, so it is NOT published on the site.
  To publish it:
    1. Fill in every section below (replace the TODO comments with your own text).
    2. Move it to _posts/ and rename it with the date, e.g. _posts/2026-12-20-mini-soc-wazuh.md
    3. Add a date line in the front matter above, e.g.  date: 2026-12-20 10:00:00 +0100
  Images: upload them to assets/img/posts/mini-soc/ and use the syntax shown below.
-->

## Why this project

<!-- TODO: 2-3 sentences. What did you want to learn? Why a SOC in a homelab? -->

## Architecture

<!-- TODO: describe the setup. Which VMs (OS, role), how they are networked, where the Wazuh manager runs. -->

<!-- Uncomment once you have a diagram (draw.io, Excalidraw...):
![Homelab architecture](/assets/img/posts/mini-soc/architecture.png)
_Homelab architecture_
-->

| Machine | OS | Role |
| ------- | -- | ---- |
| TODO    | TODO | Wazuh manager |
| TODO    | TODO | Monitored endpoint |

## Installing Wazuh

<!-- TODO: the main steps, and any problem you ran into and how you fixed it.
     Problems solved are the most interesting part for a reader. -->

```bash
# TODO: the commands you actually used
```

## What I monitor

<!-- TODO: which logs and events are collected (Windows Event Logs, Sysmon?, Linux auth logs...),
     and which Wazuh modules you enabled (FIM, vulnerability detection, SCA...). -->

## Testing detections

<!-- TODO: an attack or suspicious action you simulated (failed logins, new user created,
     suspicious PowerShell...), what Wazuh raised, and the matching MITRE ATT&CK technique. -->

<!--
![Wazuh alert](/assets/img/posts/mini-soc/alert.png)
_Alert raised by Wazuh_
-->

| Action simulated | Alert in Wazuh | MITRE ATT&CK |
| ---------------- | -------------- | ------------ |
| TODO             | TODO           | TODO         |

## What I learned and next steps

<!-- TODO: what you would do differently, and what comes next
     (custom rules, Sysmon, Sigma, integrating a threat intel feed...). -->
