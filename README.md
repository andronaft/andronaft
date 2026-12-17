<div align="center">

<p align="center">
  <img src="main.gif" alt="hi" width="180"><br>
  <img src="assets/marquee.svg" alt="Hi, I'm Andrii 👋 I build guardrails for Kubernetes, MCP servers for AI agents, tools that make logs readable again, and file tools that never leave your browser" width="560">
</p>

<p align="center">🌐 <b><a href="https://zhukovskyi.space/">zhukovskyi.space</a></b>: blog, open-source tools and Dre Dev apps</p>

</div>

### 🛠️ Things I'm building

<table>
<tr>
<td width="50%" valign="top">

#### 🛡️ [k8s-guardian](https://github.com/andronaft/k8s-guardian)
*"The YAML is valid, but will it actually run in prod?"*

Checks and safely fixes manifests, Helm charts and Kustomize, looks at the live cluster, catches breaking changes, and exports the same rules to the cluster as admission policies.

`Go` `kubectl plugin` `GitHub Action` `MCP`

</td>
<td width="50%" valign="top">

#### 🧗 [kube-belay](https://github.com/andronaft/kube-belay)
*"What would my AI agent's kubectl write break?"*

A local proxy between your agent and the cluster: every kubectl or helm write is dry-run on the API server, explained in plain words (pods behind a Service, a PVC's data, RBAC, Secrets) and waits for your yes. Hash-chained audit log, no telemetry.

`Go` `kubectl` `helm` `Claude Code` `MCP`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🩺 [health-os](https://github.com/andronaft/health-os)
*My health records, in my own Postgres, talking to any AI assistant.*

Labs, meds, wearables and food log behind guarded MCP tools. Safety rules are code, not vibes, and the AI can't save anything until I approve it.

`Python` `PostgreSQL` `pgvector` `MCP`

</td>
<td width="50%" valign="top">

#### 🔦 [Logbeam](https://github.com/andronaft/Logbeam)
*Make logs readable again.*

A browser extension: colored levels, stack traces that stick together, field filters, p95 in one click, diff between two CI runs, leaked-secret warnings. Nothing leaves your browser.

`TypeScript` `Chrome` `Firefox`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🗜️ [FileForge](https://github.com/andronaft/FileForge)
*Your files never leave your device.*

A browser extension and web app with 51 tools: crop, resize, adjust, collage, compress, HEIC → JPG, SVG → PNG, strip EXIF, merge, split, booklet and fill PDF forms, PDF → text, Markdown → PDF, rename files, diff, hashes, QR codes, and a pipeline that chains them. Ukrainian and English UI. No server, no accounts, works offline.

`JavaScript` `Chrome` `Firefox` `PWA`

</td>
<td width="50%" valign="top">

#### ☕ [jvm-fit](https://github.com/andronaft/jvm-fit)
*"Will this JVM actually fit in its container?"*

Reads your pod spec and JVM flags together and tells you before deploy: heap plus non-heap against the memory limit, CPU limits and GC choice, probes. Rules verified on real JDKs.

`Go` `Kubernetes` `JVM`

</td>
</tr>
</table>

### 📐 Open formulas and data

The maths behind my calculator apps, as small tested JavaScript with sources, and the reference tables behind them as open data (CC BY 4.0, each with a DOI):

- 🌡️ [hvac-charging-formulas](https://github.com/andronaft/hvac-charging-formulas): superheat, subcooling, PT charts, EPA leak rate
- ⚡ [electrician-calc-formulas](https://github.com/andronaft/electrician-calc-formulas): voltage drop, wire size, AWG ↔ mm²
- 🏊 [pool-chemistry-formulas](https://github.com/andronaft/pool-chemistry-formulas): CSI, LSI, chlorine and acid doses
- 🏠 [roofing-formulas](https://github.com/andronaft/roofing-formulas) · 🧱 [concrete-slab-formulas](https://github.com/andronaft/concrete-slab-formulas)
- 🧼 [soap-lye-formulas](https://github.com/andronaft/soap-lye-formulas) · 🍞 [sourdough-formulas](https://github.com/andronaft/sourdough-formulas)
- 🐝 [beekeeping-formulas](https://github.com/andronaft/beekeeping-formulas) · 🐠 [aquarium-water-formulas](https://github.com/andronaft/aquarium-water-formulas)
- 📊 [dredev-open-data](https://github.com/andronaft/dredev-open-data): 13 datasets, from refrigerant PT tables to rebar sizes

Try them in the browser: [zhukovskyi.space/calculators](https://zhukovskyi.space/calculators/)

### 📦 Latest releases

<!-- LATEST:START -->
- 🚀 **[health-os v0.5.0](https://github.com/andronaft/health-os/releases/tag/v0.5.0)** · 2026-12-17
- 🚀 **[k8s-guardian v0.8.1](https://github.com/andronaft/k8s-guardian/releases/tag/v0.8.1)** · 2026-12-04
- 🚀 **[kube-belay v0.3.0](https://github.com/andronaft/kube-belay/releases/tag/v0.3.0)** · 2026-11-30
- 🚀 **[FileForge v1.9.0](https://github.com/andronaft/FileForge/releases/tag/v1.9.0)** · 2026-11-26
- 🚀 **[Logbeam v0.10.0](https://github.com/andronaft/Logbeam/releases/tag/v0.10.0)** · 2026-11-20
<!-- LATEST:END -->

### 🧪 What I'm into

- 🤖 AI agents that are allowed to touch real data, safely
- ☸️ Kubernetes, and making it boring in production
- 📈 Observability: if it's not on a dashboard, it didn't happen
- ☕ Java since forever, Go lately, Python and TypeScript when they fit. A language is just a tool; the problem decides which one

### 🧰 Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=kubernetes,docker,aws,go,java,spring,python,ts,postgres,redis,kafka,rabbitmq,prometheus,grafana,githubactions,linux&perline=8" alt="toolbox">
</p>

<div align="center">

<img src="assets/top-langs.svg" alt="Top languages" height="150">
</div>

### 📱 Building right now: mobile apps, and I need testers

On the side I'm building about two dozen small Flutter apps for Android and iOS, published as **Dre Dev**. Each one does one job well: focus and fasting timers, calculators and PDF quotes for trades (electricians, painters, roofers, HVAC, pools, concrete), and logs for hobbies (sourdough, soap, knitting, beekeeping, aquariums, coffee). No accounts, no ads, and the data stays on your phone.

**Google Play needs testers before a new developer can publish:** at least 12 people who keep the app installed for 14 days. If you have an Android phone, it takes two minutes:

1. Join the [testers group](https://groups.google.com/g/test-dre-application). One group covers all my apps, and you can mute it.
2. Open the [testers page](https://zhukovskyi.space/testers/) on your phone, tap "Become a tester" and install the app from Google Play.
3. Keep it installed for 14 days. Opening it now and then helps a lot.

**Have an iPhone?** The first apps are on their way to the App Store, and Apple sends TestFlight invites by email. Fill in the [sign-up form](https://forms.gle/Vn9wgynXFbegDsWS7), choose iPhone, and I'll send you the link.

<p>
  <a href="https://groups.google.com/g/test-dre-application"><img src="https://img.shields.io/badge/Become_a_tester-Google_Play-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="Become a tester"></a>
  <a href="https://forms.gle/Vn9wgynXFbegDsWS7"><img src="https://img.shields.io/badge/Become_a_tester-TestFlight-0D96F6?style=for-the-badge&logo=appstore&logoColor=white" alt="Become a tester on TestFlight"></a>
  <a href="https://zhukovskyi.space/apps/"><img src="https://img.shields.io/badge/See_all_apps-zhukovskyi.space%2Fapps-36BCF7?style=for-the-badge" alt="See all apps"></a>
</p>
