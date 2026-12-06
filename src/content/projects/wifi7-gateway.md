---
title: "Wi-Fi 7 Fibre Gateway"
group: "Led with Teams"
order: 0.5
description: "A Wi-Fi 7 tri-band, 10 Gbit/s fibre home gateway for a Tier-1 European ISP, now on sale. I owned the software delivery and the certification track."
cover: wifi7_gateway.webp
thumb: wifi7_mlo.webp
tags: [cpe, wifi_7, odm, certification, delivery, broadband]
glance:
  - ["Role", "Software Product Manager"]
  - ["Client", "Tier-1 European ISP"]
  - ["Period", "Nov 2025 – Present"]
  - ["Status", "On sale to subscribers"]
lead: "A home gateway for the ISP's 10 Gbit/s fibre plan: Wi-Fi 7 tri-band with multi-link operation and an eco mode. As the ODM, we delivered the device, its firmware and the APIs the ISP's existing app needs to control it; the app itself is the ISP's.\n\nAs the single software owner toward the ISP, I took over a program that had been reset more than once, delivered 5 milestones on schedule in 6 months, took BBF.247 from booking to certificate in about 2.5 months, and shipped the gateway to subscribers."
parts:
  title: "Who owned what"
  rows:
    - ["Gateway firmware", "ODM · my scope", "Wi-Fi 7 tri-band with MLO, eco mode, and platform software releases against the agreed milestones"]
    - ["Device APIs", "ODM · my scope", "The APIs the ISP's app calls to configure the gateway, list connected devices and switch eco mode, based on the information the client listed"]
    - ["Certification", "ODM · my scope", "BBF.247 end to end, plus software compliance for the European Accessibility Act (EAA) and other required certifications"]
    - ["Subscriber app", "ISP", "Already existed on the ISP side. Subscribers use it to control the gateway remotely through our APIs"]
    - ["Commercial launch", "ISP", "Plans, pricing and retail"]
callout:
  title: "The trade-off"
  body: "The ISP's security team required removing every UART interface from the product to meet its compliance policy. That took away the simplest way to troubleshoot a unit, and testing had relied on opening each one to reach it. Keeping UART was not possible, so we needed another way in. I introduced MAC-based authentication that opens SSH access on authorized units: the ISP stays compliant and we can still troubleshoot remotely."
challenges:
  - ["Specs that grow, with no PM on the other side", "The client's spec was not final and kept growing during development. It reached us through the client's own contact and our R&D team, with no product-manager conversation in between, plus a language barrier. For auto channel selection the client had its own design, we built to our reading of it, and the two did not match. It is still being fine-tuned."]
  - ["A three-party certification loop", "A local lab in Taiwan can run pre-tests but cannot issue the BBF.247 certificate. The authorized lab in the US can. So every failure travelled from the US lab, to us, to the local lab and back, each hop adding days."]
  - ["A lab error that cost two weeks", "After the first attempt, we debugged communication and firmware OTA test builds, and the tests could not be rolled back. Only then did we find that the local lab had missed one case."]
  - ["A schedule nobody trusted", "The program had been reset more than once before I joined. I re-baselined the milestones with the client and engineering, then delivered 5 of them on schedule within 6 months."]
  - ["Wi-Fi mesh performance, still open", "Throughput between the gateway and its booster drops with several boosters or when a client roams. We are debugging it with the chipset vendor, and it is not solved yet."]
contributions:
  - ["Client-facing delivery", "Single software owner toward the ISP: milestones and release scope, plus the release notes, reports and troubleshooting communication that let the ISP follow and understand every build. In an ODM program that also means product, project, compliance and cost for anything software."]
  - ["Certification", "Ran BBF.247 end to end, from booking to certificate in about 2.5 months. For EAA compliance, pre-screened line items with engineering and cleared two-thirds of the failed items before retest."]
  - ["Secure remote troubleshooting", "Replaced the removed UART access with MAC-authenticated SSH, then extended it to production-line debugging."]
decisions:
  - ["Take the PM hat back", "With software, schedule, compliance and cost all on me, I cannot go through thousands of spec lines with the engineers. So I watch the work, and when something looks off track or short of what the client needs, I pull it out, align with the client first, and tell R&D the few points to watch. It feels like over-checking, but it gets the right feature built."]
  - ["Clear it locally, then submit once", "Every run at the authorized lab costs time, so resubmitting just to see what fails is pointless. After the miss, I stopped submitting and cleared the failures in-house for about two weeks, then sent a unit I expected to pass in one run. It did, in about two more weeks. I also registered on the lab's platform myself, so failures come back to one owner."]
  - ["Extend remote troubleshooting to the factory", "Issues the ISP finds in the field also show up at the factory. The factory has to meet the client's security requirements too, so UART is gone there as well. Any later problem or change request would then need either a remote way in or opening up the unit. I extended the same secure remote method to the production lines, so we can troubleshoot without disassembly."]
phases:
  - ["Reset", ["Inherited the program after prior schedule resets", "Re-baselined milestones with the client"]]
  - ["Stabilize", ["5 milestones on schedule within 6 months", "Remote firmware testing"]]
  - ["Certify", ["BBF.247 certificate obtained, about 2.5 months at the authorized lab", "EAA compliance"]]
  - ["Launch", ["On sale with the ISP's 10 Gbit/s fibre plan"]]
  - ["Sustain", ["Ongoing software releases", "Wi-Fi mesh performance with the chipset vendor"]]
links:
  - { label: "How an OEM project runs: from bidding to maintenance", url: "/blog/oem-from-bidding-to-maintenance/" }
  - { label: "Network 101: the brain of CPEs", url: "/blog/network-101-the-brain-of-cpes/" }
linkNote: "Client and product names are withheld under NDA."
gallery:
  - { img: wifi7_mlo.webp, caption: "Wi-Fi 7 MLO: three bands, one link", tag: "#wifi_7" }
---

## How it fits together

The gateway as layers, read from the bottom up. The teal zone is what we deliver: firmware and platform, plus the application layer with the APIs on top. The ISP's ACS server and app services sit in the cloud. In the home, devices connect to the gateway however it offers, such as Wi-Fi, Ethernet or other ways, and everything talks both ways. The booster extends the gateway's Wi-Fi, and devices can reach the cloud on their own too.

<figure class="arch wide">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 770 460" role="img" aria-labelledby="wg-arch-t wg-arch-d">
<title id="wg-arch-t">How the gateway fits with the cloud and the home network</title>
<desc id="wg-arch-d">At the top, the cloud holds the ISP's ACS server, the ISP's app services and other device clouds. The gateway, which is our scope, is built in layers: the chipset vendor's SDK at the bottom, firmware and platform above it, and an application layer with the device APIs and voice over IP (VoIP) on top. The ACS server manages the gateway, and the ISP's app services call its device APIs. In the home, a booster extends the gateway's Wi-Fi as a mesh. Client devices such as phones, laptops and smart-home devices connect to the gateway, or through the booster, over Wi-Fi, Ethernet or other ways, with traffic flowing in both directions, and they also reach their own clouds.</desc>
<defs><marker id="wg-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" class="arr-head" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<g class="zone"><rect x="16" y="26" width="738" height="98" rx="12"/>
<text class="th" x="385" y="42">Cloud</text></g>
<g class="purple"><rect x="40" y="58" width="210" height="52" rx="8"/>
<text class="th" x="145" y="76">ACS server</text>
<text class="ts" x="145" y="96">ISP · remote management</text></g>
<g class="purple"><rect x="280" y="58" width="210" height="52" rx="8"/>
<text class="th" x="385" y="76">App services</text>
<text class="ts" x="385" y="96">ISP · subscriber app</text></g>
<g class="gray"><rect x="530" y="58" width="200" height="52" rx="8"/>
<text class="th" x="630" y="76">Device clouds</text>
<text class="ts" x="630" y="96">phones · smart home</text></g>
<g class="zone"><rect x="16" y="170" width="440" height="270" rx="12"/>
<text class="th" x="236" y="188">Gateway · our scope</text></g>
<g class="teal"><rect x="36" y="206" width="400" height="56" rx="8"/>
<text class="th" x="236" y="226">Application layer</text>
<text class="ts" x="236" y="246">device APIs · configure · device list · eco mode · VoIP</text></g>
<g class="teal"><rect x="36" y="286" width="400" height="56" rx="8"/>
<text class="th" x="236" y="306">Firmware and platform</text>
<text class="ts" x="236" y="326">OS · remote management · secure troubleshooting</text></g>
<g class="gray dashed"><rect x="36" y="366" width="400" height="56" rx="8"/>
<text class="th" x="236" y="386">Chipset vendor SDK</text>
<text class="ts" x="236" y="406">Wi-Fi 7 radios · switch</text></g>
<line class="arr" x1="236" y1="262" x2="236" y2="284" marker-start="url(#wg-arrow)" marker-end="url(#wg-arrow)"/>
<line class="arr" x1="236" y1="342" x2="236" y2="364" marker-start="url(#wg-arrow)" marker-end="url(#wg-arrow)"/>
<line class="arr" x1="145" y1="110" x2="145" y2="168" marker-start="url(#wg-arrow)" marker-end="url(#wg-arrow)"/>
<text class="lbl start" x="153" y="146">management</text>
<line class="arr" x1="385" y1="110" x2="385" y2="168" marker-start="url(#wg-arrow)" marker-end="url(#wg-arrow)"/>
<text class="lbl start" x="393" y="146">device APIs</text>
<g class="zone"><rect x="560" y="170" width="194" height="270" rx="12"/>
<text class="th" x="657" y="188">Home network</text></g>
<g class="gray"><rect x="580" y="206" width="154" height="124" rx="8"/>
<text class="th" x="657" y="226">Client devices</text>
<text class="ts" x="657" y="256">Phones · laptops</text>
<text class="ts" x="657" y="274">(run the ISP app)</text>
<text class="ts" x="657" y="304">Smart home</text></g>
<g class="gray"><rect x="580" y="366" width="154" height="56" rx="8"/>
<text class="th" x="657" y="386">Booster</text>
<text class="ts" x="657" y="406">extends Wi-Fi · mesh</text></g>
<line class="arr" x1="456" y1="268" x2="578" y2="268" marker-start="url(#wg-arrow)" marker-end="url(#wg-arrow)"/>
<text class="lbl" x="517" y="234">Wi-Fi</text>
<text class="lbl" x="517" y="250">Ethernet</text>
<text class="lbl" x="517" y="286">other ways</text>
<line class="arr" x1="456" y1="394" x2="578" y2="394" marker-start="url(#wg-arrow)" marker-end="url(#wg-arrow)"/>
<text class="lbl" x="517" y="382">Wi-Fi mesh</text>
<line class="arr" x1="657" y1="330" x2="657" y2="364" marker-start="url(#wg-arrow)" marker-end="url(#wg-arrow)"/>
<line class="arr dash" x1="657" y1="110" x2="657" y2="168" marker-start="url(#wg-arrow)" marker-end="url(#wg-arrow)"/>
<text class="lbl start" x="665" y="146">own clouds</text>
</svg>
</figure>
