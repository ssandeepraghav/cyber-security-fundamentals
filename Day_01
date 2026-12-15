# Day 1: Network Fundamentals and SOC Basics

**Part of:** 20-day Cyber Security Fundamentals roadmap (self-directed)
**Environment:** my own isolated home lab, with no external targets
**Focus:** how devices communicate, IPv4 and binary, reachability testing, core SOC concepts

## Summary
I built a foundation in how networked devices communicate, then verified it hands-on in a four-machine lab: two Windows systems, a Kali Linux VM and an Ubuntu laptop, spread across a private lab network and an internet-facing path. I predicted every test result in writing before running it.

## Skills demonstrated
- Network inventory and documentation across physical and virtual interfaces
- Reading IPv4 addresses and converting binary and decimal by hand
- Reachability testing with ping, and interpreting TTL values
- Predict, test, compare discipline
- SOC fundamentals: alert triage, detection outcomes, escalation tiers

## What I did
1. **Inventoried the lab:** 4 machines and 8 network interfaces. For each, I recorded its type (physical, wireless, NAT or bridged) and whether it sat on the lab network.
2. **Predicted, then tested:** wrote predictions for 12 machine-to-machine pings and 4 internet pings, then ran them. All 16 matched my predictions.
3. **Converted addresses by hand:** four octets of a lab address and two extra values, with place-value working shown.

## Key results
| Test | Predicted | Observed |
|---|---|---|
| Lab machine-to-machine pings | 12 replies | 12 of 12 replied |
| Internet reachability from each machine | 4 replies | 4 of 4 replied |
| Lab-side interfaces with a default gateway | not predicted | none, so internet traffic left through the NAT and wireless interfaces |

## Key takeaways
- **An address belongs to an interface, not to a whole machine.** A multi-homed host has one address per interface.
- **A ping reply proves a working path and an ICMP answer.** It does not prove a machine is secure or that its other services are running. A missing reply has several possible causes, such as a firewall rule, a powered-off device or a disconnected cable.
- **TTL gives a hint about the operating system.** Linux machines replied with a value near 64 and Windows machines near 128. These are common defaults, which can be changed, so the value is a hint and not proof.
- **Each octet of an IPv4 address is 0 to 255.** 8 bits cannot hold 256.

## SOC concepts covered
- **SOC and L1 role:** monitor, triage, classify, document and escalate. L2 investigates deeper and L3 handles the hardest cases and builds detections (tiers vary by company).
- **Event, alert, incident, false positive:** an event is a log entry, an alert is a rule match, an incident is a confirmed problem needing a response, and a false positive is an alert that proves harmless on review.
- **Detection outcomes:** a false negative is the most dangerous, because an attack goes unseen. Too many false positives cause alert fatigue, which can lead to real alerts being missed.

## Scope and honesty note
All activity was in my own isolated lab. This is Day 1 of a structured learning plan. It reflects fundamentals, not production experience.

## Next
Day 2: subnetting and network mapping, ending in a lab network map.
