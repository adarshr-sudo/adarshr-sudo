### hey, I'm Adarsh 👋

I build distributed systems and then spend a surprising amount of time apologising to them.

Nine years in production software, mostly on the part that pages someone at 3am: storage, consensus, telemetry, and the Kubernetes platforms that everything else quietly hides behind. I like the debugging and the design doc in roughly equal measure.

These days I work on retail supply chain at **Tesco** — the software that decides whether your local store has milk. Before that I was a Staff Engineer at **Tessell**, and before that a series of increasingly interesting places: BitGo, Ally.io, PandoCorp, GE Digital.

---

#### the stuff I genuinely enjoy

- **Distributed systems** — not the diagram on the slide, the version at 2am with retries, partial failure and a timeout nobody expected.
- **Platform engineering** — Kubernetes on AWS and Azure, Karpenter doing the autoscaling, and paved roads so product teams never have to think about a cluster.
- **Observability** — VictoriaMetrics and Elasticsearch at scale. My job is making systems confess.
- **FinOps** — making the cloud bill smaller without making the product worse.
- **AI for ops** — letting an agent do the boring triage. Best kind of on-call is the one where the robot already found the answer.

#### things worth clicking

**[ai-cloud-ops](https://github.com/adarshr-sudo/ai-cloud-ops)** — agentic AIOps. Agents chase an incident across Kubernetes, AWS, OpenTelemetry and GitHub, then hand a human a root cause with receipts and a remediation they get to approve. LangGraph, MCP, hybrid retrieval.

**[golang/go](https://github.com/golang/go/commit/776e1709e59c2c50d93467e666d4bb8955b32ed3)** — one merged commit in the Go standard library (*math/bits*, adding an example for `OnesCount`). Small, from 2019, and still mine.

**[thanos](https://github.com/thanos-io/thanos)** — occasional contributor to the CNCF long-term metrics store. My one patch so far makes the ruler's `/api/v1/alerts` response match the Prometheus API ([#9202](https://github.com/thanos-io/thanos/pull/9202)), which is about as glamorous as infrastructure gets. I'm slowly reading my way through the storage internals — compaction, the store gateway — because that's where the interesting problems actually live. Much more reading than writing at this point, and I'm fine with that.

Separately, an AI-assisted triage workflow I built on the job cut incident MTTR from about 24 hours to under 2. My pager noticed before my manager did.

#### off the clock

🏍️ Motorcycle, ideally pointed at a mountain
🏔️ Trekking in the Himalayas
⚽ Football — the one you play with your feet
🪙 Numismatics. Small, old, inexplicably valuable coins
🌍 Solo travel with a bad plan and good luck

---

`Go` `Java` `Ruby` `Kubernetes` `AWS` `Azure` `VictoriaMetrics` `Elasticsearch` `PostgreSQL`

📫 [adarsh60019@gmail.com](mailto:adarsh60019@gmail.com) · Bengaluru, India

<sub>Currently: learning eBPF the hard way, and losing an argument with a BPF verifier.</sub>
