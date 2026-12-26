---
title: "Mission Reliability Layer"
group: "Built Solo"
subgroup: "Domain Explorations"
order: 8
description: "A product concept and clickable prototype for what happens after a body-cam is flagged: a command center that verifies and acts on alerts, and a field app that lets officers report, respond and check their own device."
cover: mission-reliability-hero.webp
thumb: mission-reliability-card.webp
tags: [ai_assisted, ux_prototype, physical_security, alert_triage, iot, device_health]
glance:
  - ["Role", "Sole PM & product designer"]
  - ["Period", "Jun 2026 – Present"]
  - ["Build", "AI-assisted web + PWA prototype"]
  - ["Status", "v3.0 done, v4.0 planning"]
lead: "A reliability layer for mission-critical connected devices. It asks whether a device will work when the mission depends on it, not just whether it is connected. Detection, verification, recovery and audit run as one workflow, shared by the command center and the officers in the field."
why:
  title: "Why Mission Reliability?"
  body:
    - "Years of million-scale connected products taught me how complex IoT architectures get. EMT training and volunteering in a body-cam during a high-conflict recall campaign changed how I see reliability: a device that shows online while silently failing puts the person wearing it at risk."
    - "This project redirects my connected-product background toward public safety, starting with body-cam fleets: the command center that watches them and the officers who wear them."
callout:
  title: "Scope"
  items:
    - "Detection is assumed. The prototype runs on simulated alerts, each carrying a type, a confidence score and the evidence for and against."
    - "What I designed: the three surfaces below, all sharing one event record."
    - "I wrote no code by hand. How I used AI is at the end of the page."
parts:
  title: "What's in the prototype"
  rows:
    - ["Group dashboard", "Command center operator", "Group status by colour, list and map views, audit log, urgent broadcast with a live roster"]
    - ["Verification queue", "Command center operator", "Alerts that need a human call, with a required note and a follow-up action"]
    - ["Field app", "Field officer, on a phone", "On-duty device health, reports, control-center requests and chat, swap, battery and resync"]
challenges:
  - ["Fake online", "Body-cams can freeze, stop recording or stop syncing while still reporting a healthy state, so uptime monitoring misses them. I defined the signal patterns detection should look for, such as a healthy heartbeat with zero upload bytes, or a frozen frame counter."]
  - ["A phone used mid-task", "Officers check it while working, often one-handed in gloves. Status has to read in two seconds, and a report has to take two taps."]
  - ["Alert trust", "Operators have to verify every detection without rubber-stamping ambiguous alerts just to clear the queue."]
  - ["Accuracy vs. speed", "Simulation showed auto-detection slipping from 90% to 85% raises the manual-catch share from 10% to 15% and costs about 67% of projected revenue. Slow detection cost about 27%, and only once more than 30% of cases were slow."]
decisions:
  - ["One event record, two views", "A report from the phone is the same record the operator verifies, and its status mirrors back to the officer. Nothing in the app creates a side channel the command center cannot see."]
  - ["No dead ends", "Every alert ends as Confirmed, Unresolved or False alarm, each with a written note. Unresolved returns at a set time, and a failed follow-up retries, then escalates."]
  - ["Guard against fatigue", "Clearing a high-confidence detection needs a second-source check, and several fast false alarms in a row trigger a warning."]
  - ["Key action points only on the phone", "Recording, connection, data sync and battery. If a number would not change what the officer does next, it stays in the command center."]
  - ["Hardware stays the emergency channel", "A phone button is too slow when it matters. The app makes sure everyone hears an urgent broadcast: it takes over the screen, each officer answers in one tap, and the operator sees who has not answered."]
  - ["Append-only records", "Officers can add to a mission record for 24 hours, then it locks and changes need a signed amendment. The window is a customer or regulatory choice, so the UI does not expose it."]
phases:
  - ["Discovery & simulation", ["Framed the fake-online problem with AI playing stakeholders and critics", "Modeled detection speed and accuracy against trust and revenue"]]
  - ["v1.0 Group dashboard", ["Group status by risk, list and map views, audit log", "Removed analytics so the screen answers one question: which group needs me now"]]
  - ["v2.0 Verification queue", ["Confirmed, Unresolved or False alarm, each with a required note", "Reliability metrics and decision log"]]
  - ["v3.0 Field app", ["PWA prototype: on-duty device health, reports, control-center requests, swap and resync", "Urgent broadcast with a live roster on the command center"]]
  - ["v4.0 Planning", ["Group page Swap, Resync and Memo write to the same record as the queue"]]
links:
  - { label: "Command center", url: "https://maudes.github.io/mission-reliability-project/index.html" }
  - { label: "Field app", url: "https://maudes.github.io/mission-reliability-project/field.html" }
  - { label: "GitHub", url: "https://github.com/maudes/mission-reliability-project" }
  - { label: "Slides", url: "https://docs.google.com/presentation/d/1OGXcHpSyM5nTwTitZ5yXQvQ0uoZkcpfTF5sR_sCxuRk/edit?usp=sharing" }
linkNote: "Open the field app on a phone or in a narrow window."
gallery:
  - { img: mission-reliability-map.jpg, caption: "Group detail · map view", tag: "#command_center", wide: true }
  - { img: mission-reliability-trends.jpg, caption: "Reliability metrics", tag: "#metrics" }
  - { img: mission-reliability-broadcast.webp, caption: "Urgent broadcast", tag: "#field_app" }
---

## How it works

From device signal to audit record. The dashed box is assumed: the prototype feeds it simulated alerts. Failures are caught from two directions, the system and the officer, and both land in the same verification record.

<figure class="arch wide">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 770 510" role="img" aria-labelledby="mr-arch-t mr-arch-d">
<title id="mr-arch-t">Mission Reliability overall flow</title>
<desc id="mr-arch-d">Body-cam signals feed an assumed detection layer, which sends alerts with type, confidence and evidence to the command center. There, the dashboard ranks groups by risk, group detail shows devices and a map, and every alert goes to human verification. Verification has three outcomes: False alarm is logged with a note, Unresolved returns to verification when its re-check time is due, and Confirmed triggers a swap or resync. False alarms and confirmed issues go to the decision log and metrics, and a rising manual-catch fraction there signals that detection is degrading. On the officer's phone, the field app shows on-duty device health and urgent broadcasts. Proactive reports from the officer go straight to verification. Confirmed issues reach the officer as passive requests to confirm, swap, resync or check. Other operations include chatting with or calling control, recording on or off, and swap, battery and resync. Every app action goes to an audit record, where the officer can add missing detail within 24 hours.</desc>
<defs><marker id="mr-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M2 1L8 5L2 9" fill="none" class="arr-head" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<g class="gray"><rect x="40" y="20" width="200" height="52" rx="8"/>
<text class="th" x="140" y="38">Body-cam signals</text>
<text class="ts" x="140" y="56">heartbeat · recording · upload</text></g>
<line class="arr" x1="105" y1="72" x2="105" y2="98" marker-end="url(#mr-arrow)"/>
<g class="gray dashed"><rect x="40" y="100" width="200" height="56" rx="8"/>
<text class="th" x="140" y="118">Detection · assumed</text>
<text class="ts" x="140" y="138">type · confidence · evidence</text></g>
<g class="zone"><rect x="28" y="180" width="448" height="312" rx="12"/>
<text class="th" x="252" y="198">Command center</text></g>
<line class="arr" x1="105" y1="156" x2="105" y2="212" marker-end="url(#mr-arrow)"/>
<text class="lbl start" x="113" y="170">alert</text>
<g class="purple"><rect x="40" y="214" width="130" height="56" rx="8"/>
<text class="th" x="105" y="232">Dashboard</text>
<text class="ts" x="105" y="252">groups by risk</text></g>
<line class="arr" x1="170" y1="242" x2="186" y2="242" marker-end="url(#mr-arrow)"/>
<g class="purple"><rect x="188" y="214" width="130" height="56" rx="8"/>
<text class="th" x="253" y="232">Group detail</text>
<text class="ts" x="253" y="252">devices · map</text></g>
<line class="arr" x1="318" y1="236" x2="334" y2="236" marker-end="url(#mr-arrow)"/>
<g class="amber"><rect x="336" y="214" width="130" height="56" rx="8"/>
<text class="th" x="401" y="232">Verify</text>
<text class="ts" x="401" y="252">human review + note</text></g>
<path class="arr" d="M401 270V294H105V328" marker-end="url(#mr-arrow)"/>
<line class="arr" x1="253" y1="294" x2="253" y2="328" marker-end="url(#mr-arrow)"/>
<line class="arr" x1="401" y1="294" x2="401" y2="328" marker-end="url(#mr-arrow)"/>
<g class="gray"><rect x="40" y="330" width="130" height="56" rx="8"/>
<text class="th" x="105" y="348">False alarm</text>
<text class="ts" x="105" y="368">logged with a note</text></g>
<g class="amber"><rect x="188" y="330" width="130" height="56" rx="8"/>
<text class="th" x="253" y="348">Unresolved</text>
<text class="ts" x="253" y="368">re-check later</text></g>
<path class="arr dash" d="M318 358H327V258H334" marker-end="url(#mr-arrow)"/>
<text class="lbl start" x="332" y="282">when due</text>
<g class="teal"><rect x="336" y="330" width="130" height="56" rx="8"/>
<text class="th" x="401" y="348">Confirmed</text>
<text class="ts" x="401" y="368">swap · resync</text></g>
<line class="arr" x1="105" y1="386" x2="105" y2="418" marker-end="url(#mr-arrow)"/>
<line class="arr" x1="401" y1="386" x2="401" y2="418" marker-end="url(#mr-arrow)"/>
<g class="gray"><rect x="40" y="420" width="426" height="56" rx="8"/>
<text class="th" x="253" y="438">Decision log &amp; metrics</text>
<text class="ts" x="253" y="458">auto-detection rate · manual-catch fraction</text></g>
<path class="arr dash" d="M40 448H16V128H38" marker-end="url(#mr-arrow)"/>
<text class="lbl" x="7" y="300" transform="rotate(-90 7 300)">manual-catch rising = detection degrading</text>
<g class="zone"><rect x="488" y="20" width="278" height="442" rx="12"/>
<text class="th" x="627" y="38">Field app · officer phone</text></g>
<g class="gray"><rect x="498" y="52" width="258" height="70" rx="8"/>
<text class="th" x="627" y="70">On duty</text>
<text class="ts" x="627" y="90">recording · connection · sync · battery</text>
<text class="ts" x="627" y="106">urgent broadcast, one-tap answer</text></g>
<g class="purple"><rect x="498" y="134" width="258" height="70" rx="8"/>
<text class="th" x="627" y="152">Proactive</text>
<text class="ts" x="627" y="172">officer reports a problem</text>
<text class="ts" x="627" y="188">goes straight to Verify</text></g>
<g class="teal"><rect x="498" y="216" width="258" height="70" rx="8"/>
<text class="th" x="627" y="234">Passive</text>
<text class="ts" x="627" y="254">command center request or notice</text>
<text class="ts" x="627" y="270">confirm, swap, resync, check</text></g>
<g class="gray"><rect x="498" y="298" width="258" height="70" rx="8"/>
<text class="th" x="627" y="316">Other operations</text>
<text class="ts" x="627" y="336">chat or call control · record on/off</text>
<text class="ts" x="627" y="352">swap · battery · resync</text></g>
<g class="amber"><rect x="498" y="380" width="258" height="70" rx="8"/>
<text class="th" x="627" y="398">Audit record</text>
<text class="ts" x="627" y="418">add missing detail within 24 h</text>
<text class="ts" x="627" y="434">window set by regulation, adjustable</text></g>
<path class="arr" d="M498 169H480V226H468" marker-end="url(#mr-arrow)"/>
<path class="arr" d="M466 350H486V264H496" marker-end="url(#mr-arrow)"/>
<path class="arr" d="M498 415H480V448H468" marker-end="url(#mr-arrow)"/>
</svg>
</figure>

### Swimlane: one alert from detection to audit

One alert across the four parties. A field report and a system alert enter the same queue, and every branch ends in the decision log.

<figure class="arch wide">
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 770 590" role="img" aria-labelledby="mr-seq-t mr-seq-d">
<title id="mr-seq-t">Swimlane: one alert from detection to audit</title>
<desc id="mr-seq-d">Four lanes: operator, shared record, field officer, and the assumed detection layer. Detection sends an alert with type, confidence and evidence to the shared record, and the dashboard ranks the group by risk for the operator, who opens the group page and finds the device. A field officer's manual report skips detection and enters the same verification queue. The operator reviews signals, system reasoning and memos. If Confirmed, the operator records a decision with a note and picks a follow-up; the officer gets a request card to swap or resync, completes the steps, and the result returns to the operator, who retries or escalates if it failed. If Unresolved, the operator adds a note and a re-check time, and the alert returns to the queue when due. If False alarm, the operator adds a note, with a second-source check when confidence is 80% or more. Finally the decision log and metrics are updated.</desc>
<defs><marker id="mr-seq-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M2 1L8 5L2 9" fill="none" class="arr-head" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<line class="life" x1="90" y1="62" x2="90" y2="576"/>
<line class="life" x1="320" y1="62" x2="320" y2="576"/>
<line class="life" x1="530" y1="62" x2="530" y2="576"/>
<line class="life" x1="690" y1="62" x2="690" y2="576"/>
<g class="purple"><rect x="20" y="16" width="140" height="46" rx="8"/>
<text class="th" x="90" y="32">Operator</text>
<text class="ts" x="90" y="50">command center</text></g>
<g class="amber"><rect x="250" y="16" width="140" height="46" rx="8"/>
<text class="th" x="320" y="32">Shared record</text>
<text class="ts" x="320" y="50">one event record</text></g>
<g class="teal"><rect x="460" y="16" width="140" height="46" rx="8"/>
<text class="th" x="530" y="32">Field officer</text>
<text class="ts" x="530" y="50">field app</text></g>
<g class="gray dashed"><rect x="620" y="16" width="140" height="46" rx="8"/>
<text class="th" x="690" y="32">Detection</text>
<text class="ts" x="690" y="50">device · assumed</text></g>
<line class="arr" x1="690" y1="104" x2="322" y2="104" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="505" y="96">Alert: type, confidence, evidence</text>
<line class="arr" x1="320" y1="134" x2="92" y2="134" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="205" y="126">Dashboard ranks the group by risk</text>
<path class="arr" d="M90 158H118V170H92" marker-end="url(#mr-seq-arrow)"/>
<text class="msg start" x="126" y="166">Open group page, find the device</text>
<line class="arr" x1="530" y1="200" x2="322" y2="200" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="425" y="192">Manual report (skips detection)</text>
<line class="arr" x1="320" y1="230" x2="92" y2="230" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="205" y="222">Enters the same verification queue</text>
<path class="arr" d="M90 254H118V266H92" marker-end="url(#mr-seq-arrow)"/>
<text class="msg start" x="126" y="262">Review signals, reasoning, memos</text>
<rect class="frame" x="24" y="284" width="728" height="246" rx="8"/>
<text class="sect" x="744" y="298">Confirmed</text>
<line class="arr" x1="90" y1="312" x2="318" y2="312" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="205" y="304">Decision + note, pick follow-up</text>
<line class="arr" x1="320" y1="342" x2="528" y2="342" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="425" y="334">Request card: swap or resync</text>
<line class="arr" x1="530" y1="372" x2="322" y2="372" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="425" y="364">Steps done, new device checked</text>
<line class="arr" x1="320" y1="402" x2="92" y2="402" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="205" y="394">Result; retry or escalate if failed</text>
<line class="frame" x1="24" y1="418" x2="752" y2="418"/>
<text class="sect" x="744" y="432">Unresolved</text>
<line class="arr" x1="90" y1="444" x2="318" y2="444" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="205" y="436">Note + re-check time</text>
<line class="arr" x1="320" y1="474" x2="92" y2="474" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="205" y="466">Back in the queue when due</text>
<line class="frame" x1="24" y1="490" x2="752" y2="490"/>
<text class="sect" x="744" y="504">False alarm</text>
<line class="arr" x1="90" y1="516" x2="318" y2="516" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="205" y="508">Note; second-source check if ≥ 80%</text>
<line class="arr" x1="320" y1="560" x2="92" y2="560" marker-end="url(#mr-seq-arrow)"/>
<text class="msg" x="205" y="552">Decision log and metrics updated</text>
</svg>
</figure>

## One screen, four versions

The dashboard is the screen that changed most, from a side project workshop in June to the current version.

![The dashboard in four versions: June, a first prototype in Chinese with headline metrics and device tables; July with one card per group; December with solid risk colours; and the current version with quieter text and matching data.](../../assets/resume/mission-reliability-four-versions.webp)

| Version | What changed |
|---|---|
| 1 · June | First prototype, from an idea in a side project workshop. Headline metrics, a trends tab and full device tables. A lot to read before knowing where to look |
| 2 · July | Analytics removed, so the screen answers one question: which group needs me now. One card per group, with filters and the last action |
| 3 · December | Solid red or amber for risk, white when normal. A 30-minute check-in trace and a link to the verification queue |
| 4 · Current | Every screen reads the same device data, so the trace and summary now match it. Quieter labels and cards of equal size |

The latest round used the review approach I built while working on [GoJob](/resume/gojob/#reviewing-the-interface): `ui-check` to find what is broken or unnecessary, then `before-after-review` to compare each change with the old screen before accepting it.

## Building it with AI

I treated AI as a team of reviewers, not a writer. It questioned the concept, ran the business case and built the prototype. I made the product calls.

| Step | What I had AI do | What came out |
|---|---|---|
| Sharpen the idea | Take different stakeholder roles and question the concept | A sharper problem: device integrity at the critical moment, not uptime |
| Challenge | Push back on assumptions instead of agreeing | Weak points found early, such as telling a device defect from a fake-online event |
| Research | Compare how existing body-cam products handle emergency alerting | What belongs in the app and what stays on hardware |
| Simulate | Run a business-case model from angles I chose | Accuracy matters more than speed, so the product centres on verification and recovery |
| Prototype | Build the dashboard, queue and field app | Three connected surfaces on one data model |
