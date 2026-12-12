# Awesome-Continuous-Code-Profiling

# Awesome Continuous Code Profiling 🌟



> **Top Continuous Code Profiling (Opensource)**  

> A curated list of the best continuous / always-on code profilers for production environments — with a strong focus on **open-source** and self-hostable solutions.  

> 🌟 **Star if you like it!** 🌟



Continuous profiling collects CPU, memory, and other profiles from running applications with very low overhead, stores them over time, and lets you query flame graphs and compare periods. Commercial platforms such as Datadog Continuous Profiler, New Relic, Dynatrace, and Polar Signals Cloud offer polished hosted experiences, while mature open-source projects (Grafana Pyroscope, Parca, Intel Continuous Profiler / gProfiler, and others) enable full self-hosting and deep customization.



This list prioritizes **open-source GitHub projects and self-hostable tools** while keeping SaaS/hosted platforms clearly separated.



## Table of Contents



- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS / Hosted Platforms

These are popular commercial continuous profiling and APM platforms, sorted by company size (valuation / revenue, descending):

| Product | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon CodeGuru Profiler](https://aws.amazon.com/codeguru/)** | Cloud-native continuous profiler for JVM and Python applications on AWS. | ~$0.005 per sampling hour (beyond free tier) | Free for the first 36,000 sampling hours/month | Amazon / AWS (~$3T market cap; AWS ~$169B annualized revenue) |
| **[Google Cloud Profiler](https://cloud.google.com/profiler)** | Low-overhead continuous CPU and heap profiler for Go, Java, Node.js, and Python on GCP. | $0 (included with Google Cloud) | Free forever; subject to API quotas (deployments/day & update requests/min) | Google / Alphabet (~$2T+ market cap) |
| **[AppDynamics](https://www.appdynamics.com/)** | Enterprise APM with code-level diagnostics and profiling capabilities (Cisco / Splunk Observability). | $6/month per CPU core (Infrastructure); $33/month (Premium); $50/month (Enterprise) | 30-day free trial with restricted deep code-level diagnostics and retention | Cisco (acquired AppDynamics for $3.7B; Cisco ~$200B+ market cap) |
| **[Datadog Continuous Profiler](https://www.datadoghq.com/product/code-profiling/)** | Always-on production profiler tightly integrated with Datadog APM, metrics, and traces. | $19–$23/host/month (standalone); $40/host/month (APM Enterprise, billed annually) | 14-day full-platform free trial; permanent free tier covers up to 5 hosts (1-day metric retention, no APM/Profiler) | Datadog (~$59B EV / ~$4.5B FY26E revenue) |
| **[Dynatrace](https://www.dynatrace.com/)** | AI-powered observability with automatic continuous profiling and code-level insights. | $0.01 per memory-GiB-hour (~$58/month for an 8 GiB host) | 15-day full-platform free trial (no permanent free tier) | Dynatrace (~$14B market cap / ~$2.18B TTM revenue) |
| **[Grafana Cloud (Pyroscope)](https://grafana.com/products/cloud/)** | Managed offering of Grafana Pyroscope with seamless Grafana integration. | $19/month (Pro base) + ~$0.05/GB process, ~$0.40/GB write, ~$0.10/GB/mo retain | Free forever: 50 GB profile ingestion/month, 14-day retention | Grafana Labs (~$9B valuation / $600M+ ARR) |
| **[New Relic](https://newrelic.com/)** | Full-stack observability platform with continuous code-level profiling. | $10 for 1st Full Platform user ($99/user/mo additional, Standard) + $0.40/GB ingest | Free forever: 100 GB/month ingest (hard stop), 1 Full Platform user, unlimited Basic users, 8-day retention | New Relic (acquired for ~$6.5B) |
| **[Elastic Observability / Profiling](https://www.elastic.co/observability)** | Elastic’s eBPF-based Universal Profiling integrated with Elasticsearch and Kibana. | $99/month (Elastic Cloud Standard tier) | 14-day free trial with full Universal Profiling access | Elastic N.V. (~$1.87B TTM revenue) |
| **[Polar Signals Cloud](https://www.polarsignals.com/)** | Hosted eBPF-based continuous profiling service built by the creators of Parca. | $50 per 100 million samples/month | 14-day free trial of Pro tier with rate limits (no permanent free tier) | Dash0 (acquired Polar Signals; Dash0 valued at $1B) |
| **[JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html)** | Commercial Java profiler for production and development environments. | $549 one-time (Single Developer perpetual license); $2,199 (Floating license) | 10-day fully functional free trial (no feature restrictions) | ej-technologies GmbH (privately held, undisclosed revenue; 30,000+ customers) |



## Open-Source GitHub Projects



Open-source continuous profilers and related tools that can be self-hosted. These form the core of modern always-on profiling stacks.



### Leading Continuous Profilers



- **[grafana/pyroscope](https://github.com/grafana/pyroscope)** (Grafana Pyroscope)  

  Leading open-source continuous profiling database. Stores CPU, memory, and other profiles over time, supports many languages, and integrates tightly with Grafana. (Formerly Pyroscope + Phlare). AGPL-3.0. The most widely adopted open-source continuous profiler.



- **[parca-dev/parca](https://github.com/parca-dev/parca)** + **[parca-dev/parca-agent](https://github.com/parca-dev/parca-agent)**  

  Open-source continuous profiling system using eBPF. Agent collects stack traces with near-zero overhead (no code changes), server stores and queries profiles with Prometheus-style labels. Apache-2.0. Created and maintained by Polar Signals.



- **Intel Continuous Profiler / gProfiler** (originating from Granulate)  

  Open-source continuous profiler (Apache-2.0) that combines multiple sampling profilers into unified flame graphs. Supports Kubernetes-native filtering and multi-language profiling with low overhead. Evolved from gProfiler after Intel’s acquisition of Granulate.



### eBPF & System-Wide Profiling



- **OpenTelemetry eBPF Profiler**  

  Emerging open-source whole-system, cross-language profiler under the OpenTelemetry umbrella. Focuses on broad, low-overhead collection.



- **[coroot/coroot](https://github.com/coroot/coroot)**  

  Open-source observability platform that uses eBPF to collect metrics, logs, traces, *and* profiling data with automatic discovery.



- **Pixie** (and related eBPF observability projects)  

  Open-source Kubernetes-native observability that includes dynamic eBPF-based insights useful for performance analysis.



### Language-Specific & Sampling Profilers (often used continuously)



- **[benfred/py-spy](https://github.com/benfred/py-spy)**  

  Sampling profiler for Python. Extremely low overhead, safe for production, can attach to running processes without restart.



- **async-profiler** (Java)  

  Popular low-overhead sampling profiler for Java/JVM applications, frequently used in continuous or on-demand production profiling.



- **pyinstrument**, **scalene**, **memray**, **line_profiler**  

  High-quality open-source Python profilers (CPU, memory, line-level) that complement continuous system profilers.



### Supporting Ecosystem



- pprof (Go’s profiling format and tools) — widely used as the interchange format by many continuous profilers.

- Flame graph visualization libraries and Grafana panels that work with Pyroscope, Parca, and others.

- eBPF tooling (bpftrace, bcc, etc.) used as building blocks for custom continuous profilers.



> **Tip**:  

> - For a full open-source continuous profiling stack → **Grafana Pyroscope** (storage + UI) or **Parca** (eBPF-first, Prometheus-like).  

> - For Kubernetes / node-wide zero-instrumentation → **Parca Agent** or Intel Continuous Profiler.  

> - Combine with OpenTelemetry for unified traces + profiles.



## How to Contribute



Contributions are welcome and encouraged!



1. Fork the repository

2. Add a new tool under the appropriate section (keep SaaS and Open-Source strictly separate)

3. Use the same format: **Name** — short description + key features + license/link

4. Prefer actively maintained projects with clear documentation, low overhead, and production readiness

5. Submit a Pull Request



Please keep descriptions neutral and factual. Open-source and self-hostable projects are the primary focus of this list.



## Disclaimer



This is a community-curated list for informational and educational purposes only.  

Inclusion does not constitute an endorsement.  



Continuous profilers collect detailed runtime data. Always review privacy, security, sampling rates, storage costs, and operational overhead before enabling them in production. Open-source solutions give maximum control but require you to operate the storage, retention, and querying layers yourself.



Commercial platforms offer integrated support, longer retention, and advanced analytics; open-source stacks offer transparency, portability, and cost efficiency.



---



**Made with ❤️ for the open-source observability community**  

If this list helped you, please ⭐ the repo!
