---
title: "Wi-Fi 7 XGS-PON Gateway"
group: "Led with Teams"
order: 0.5
description: "A Wi-Fi 7 tri-band XGS-PON home gateway for a Tier-1 European ISP, now on sale. I owned the software delivery and the certification track."
cover: wifi7-gateway-hero-sand.webp
thumb: wifi7-gateway-card-sand.webp
tags: [cpe, wifi_7, odm, certification, delivery, broadband]
glance:
  - ["Role", "Software Product Manager"]
  - ["Client", "Tier-1 European ISP"]
  - ["Period", "Nov 2025 – Present"]
  - ["Status", "On sale to subscribers"]
lead: "A home gateway for the ISP's 10 Gbit/s fibre plan: Wi-Fi 7 tri-band with multi-link operation and an eco mode. As the ODM, we delivered the device, its firmware and the APIs the ISP's existing app needs to control it; the app itself is the ISP's.\n\nAs the single software owner toward the ISP, I took over a program that had been reset more than once, delivered 5 milestones on schedule in 6 months, earned the BBF.247 certificate in about 2.5 months from booking and the Wi-Fi 7 certificate after a hard first run, and shipped the gateway to subscribers."
parts:
  title: "Who owned what"
  rows:
    - ["Gateway firmware", "ODM · my scope", "Wi-Fi 7 tri-band with MLO, eco mode, and platform software releases against the agreed milestones"]
    - ["Device APIs", "ODM · my scope", "The APIs the ISP's app calls to configure the gateway, list connected devices and switch eco mode, based on the information the client listed"]
    - ["Certification", "ODM · my scope", "BBF.247 and Wi-Fi 7 certification end to end, plus software compliance for the European Accessibility Act (EAA), which another owner filed together with CE"]
    - ["Subscriber app", "ISP", "Already existed on the ISP side. Subscribers use it to control the gateway remotely through our APIs"]
    - ["Commercial launch", "ISP", "Plans, pricing and retail"]
challenges:
  - ["A reset schedule and a spec that kept growing", "The program had been reset more than once before I joined, and the client's spec was not final: it kept growing during development and reached us through the client's contact and our R&D team, with no product-manager conversation in between and a language barrier on top. For auto channel selection, we built to our reading of the client's own design and the two did not match. It is still being fine-tuned."]
  - ["Certification through labs that misread the scope", "A local lab in Taiwan can pre-test but cannot issue the BBF.247 certificate. Only the authorized lab in the US can, and a failed run there produces a fail report. After the Taiwan lab passed everything, two cases still failed in the US: they had been tested the wrong way, so what the certification really requires was never covered. EAA, filed with CE by another owner, showed the same pattern, with many failures coming from scope the lab had misunderstood."]
  - ["A chipset on R1, a test plan on R2", "Wi-Fi 7 R2 runs alongside R1 and becomes mandatory at the end of 2026. Our chipset only supports R1, but the compliance team that filed for us likely ticked R2 across the board, and we only found out when one part kept failing and the lab said it was testing R2. We had applied just before the cutover, so R1 was still allowed, but the lab's environment had already moved to R2 with no R1 setup left."]
  - ["UART removed, troubleshooting still needed", "The ISP's security team required removing every UART interface to meet its compliance policy. That took away the simplest way to troubleshoot a unit, and testing had relied on opening each one to reach it. The factory has to meet the same requirement, yet its final whole-unit check and any later client request still need a way in."]
contributions:
  - ["Re-baselined the plan, and took the PM hat back", "Re-baselined the milestones with the client and engineering and delivered 5 on schedule within 6 months. I cannot review thousands of spec lines with R&D, so I watch the work, pull out anything off track, align with the client first, and tell R&D the points to watch."]
  - ["Ran BBF.247 end to end", "Booked and ran the whole process, about 2.5 months to the certificate. After the fail report I spent about two weeks correcting the test method with the Taiwan lab and resubmitted only when I expected a pass. For EAA, I traced the failures to misread scope and cleared two-thirds of the failed items before retest."]
  - ["Certified Wi-Fi 7 at R1 inside an R2 lab", "Ran Wi-Fi 7 certification end to end. I agreed with the lab, then the chipset vendor, then both together, to run R1 features in the R2 environment and certify at R1. Daily checks and test synchronization with the vendor cleared the failures, about 1.5 months late."]
  - ["MAC-authenticated SSH, from R&D to the factory", "Introduced MAC-based authentication that opens SSH on authorized units, so the ISP stays compliant and we can troubleshoot remotely without disassembly. I extended the same method to the production lines."]
phases:
  - ["Reset", ["Inherited the program after prior schedule resets", "Re-baselined milestones with the client"]]
  - ["Stabilize", ["5 milestones on schedule within 6 months", "Remote firmware testing"]]
  - ["Certify", ["BBF.247 certificate obtained, about 2.5 months at the authorized lab", "Wi-Fi 7 certificate obtained (R1), about 1.5 months later than planned", "EAA compliance"]]
  - ["Launch", ["On sale with the ISP's 10 Gbit/s fibre plan"]]
  - ["Sustain", ["Ongoing software releases", "Wi-Fi mesh performance with the chipset vendor"]]
links:
  - { label: "How an OEM project runs: from bidding to maintenance", url: "/blog/oem-from-bidding-to-maintenance/" }
  - { label: "Network 101: the brain of CPEs", url: "/blog/network-101-the-brain-of-cpes/" }
linkNote: "Client and product names are withheld under NDA."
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
