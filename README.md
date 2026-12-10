# Michael Olszewski

**PharmD, BCPS, BCCCP · Platform & DevOps Engineer · Clinical AI Developer · Charlotte, NC**
molszewski423@gmail.com

**Open to:** full-time roles in platform engineering, DevOps, solutions architecture, clinical AI development, clinical solutions and clinical product, ideally in healthcare or pharma but not limited to them, as well as consulting and freelance work.

---

Two decades in critical care and infectious disease gives you a particular perspective on clinical data: you learn quickly that the difference between a real safety signal and statistical noise can matter enormously. That experience is what led me to build my own clinical AI tooling rather than wait for commercial platforms to catch up. I led my organization to IDSA Antimicrobial Stewardship Center of Excellence designation, and somewhere along the way, a lifelong passion for Linux became the infrastructure that runs it all.

Everything here, the clinical AI work, the homelab infrastructure, the DevOps and cloud work, has been built entirely in my own time, outside of my clinical pharmacist role. That is precisely the point. This is what I do because I find it genuinely compelling, and it is why I am now looking for engineering roles where these skills are the job, not the hobby.

The technical foundation goes back further than most. At 10 years old I was writing BASIC, cracking open computers to learn how the hardware worked, and dialing into BBS services on a 286 running MS-DOS, years before the web existed. The command line, the hardware, the problem-solving at the system level: none of it has ever felt foreign. What has changed is that all that accumulated instinct now has a real and productive outlet.

---

## LocumView

### [locumview](https://github.com/molszewski423/locumview) · [locumview.com](https://locumview.com)

Open-source virtual desktop platform for regulated environments, built in the open on Red Hat Enterprise Linux 10, and my main platform-engineering portfolio piece. Desktops are reached only through the browser, via Apache Guacamole behind Keycloak SSO with enforced MFA and Red Hat IdM; RDP is never exposed, and public access runs through an outbound-only Cloudflare Tunnel.

**Version one is complete (October 2026):**
- The desktop is a signed RHEL 10 bootc image, built, signed (cosign) and attested (SBOM) by CI, installed with LUKS on the vTPM, and provisioned by OpenTofu from a clean clone with zero manual steps. Destroyed and rebuilt from the repository, it passes the DISA STIG image profile with 0 failures, with the OpenSCAP evidence committed beside the code and mapped to HIPAA technical safeguards.
- Encryption on every network hop, including WireGuard between cluster nodes; secrets in the repo only as SOPS + age ciphertext; every check re-run by CI on each push.
- LocumView's own desktop components ship as signed, version-pinned RPMs, and desktops accept only images signed with the project key.

**Clinical AI module (live demo since November 2026):** a SMART on FHIR app inside a synthetic OpenEMR, opened from the hardened desktop. Deterministic rules flag findings across antimicrobial stewardship, IV to PO conversion, adverse drug event monitoring and opioid stewardship; a pinned local model explains each finding, behind a guard that withholds any explanation naming data the finding does not contain. The scenario library is 32 synthetic patients, each reviewed against the primary guidelines, with negative controls checked in CI. Nothing leaves the boundary: no real patient data, local inference only. The EHR answers only to LocumView desktops, which present a short-lived certificate from an IdM sub-CA with its key held in the desktop's TPM, so it opens with a single MFA sign-in.

**Catalyst (in progress):** an AI-focused development platform and open-source contribution project, built to help clinicians and other domain experts deepen their engineering skills through practical, reviewable work. It runs standalone or as a desktop delivered through the LocumView access layer.

The workspace is designed to be distribution agnostic: a SUSE / openSUSE variant is in progress and Debian is planned. Architecture, ADRs, roadmap and the full build log with evidence live in the repo.

---

## Foundational clinical AI projects

Not in active development, but the groundwork for LocumView's clinical AI module: the local-inference approach, the stewardship logic and the lessons from both carried straight into it.

### [pv-workbench](https://gitlab.com/molszewski423/pv-workbench)

Pharmacovigilance platform for signal detection, MedDRA coding, ICSR narrative drafting and literature monitoring, built around a tiered local LLM stack. PRR/ROR disproportionality analysis against FDA FAERS using Evans criteria, with continuity correction for sparse data, Yates' chi-squared correction and artifact exclusion. RAG over ICH/FDA/EMA guidelines via ChromaDB. All inference ran on a local GPU via Ollama.

### [ams-intelligence](https://gitlab.com/molszewski423/ams-intelligence)

Antimicrobial stewardship platform surfacing resistance trends, utilization signals and clinical decision support, backed by two decades of hands-on AMS program leadership. Confounding by indication was explicitly modeled: last-resort antibiotics treat the sickest patients in the building, and the platform was built to catch that bias.

---

## RingCatch Agency

### ringcatch-agency (private repo) · [ringcatch.io](https://ringcatch.io)

An AI agency stack for local small businesses that I built and operated as a learning project. It is an autonomous multi-agent system on Kubernetes: a FastAPI orchestrator with 22 tool endpoints drives scraping, outreach, inbox monitoring and billing agents over an internal event bus, with self-healing recovery (a support agent that detects unhealthy pods, captures their logs and restarts them through the Kubernetes API) and multi-provider LLM routing. The full pipeline from lead scraping to booking was built end to end.

**LLM routing:** Gemini 2.5 Flash → local Ollama (gemma4:26b) → Groq llama-3.3-70b → Groq llama-3.1-8b

Source is private; happy to walk through the architecture and code directly.

---

## Infrastructure & Homelab

A three-node k3s cluster on mixed hardware, run like production:

| Node | Role |
|---|---|
| **Control plane** | 24/7 low-power server (embedded etcd), Traefik ingress, identity and backups |
| **GPU worker** | Workstation with an RTX 5060 Ti 16 GB: local LLM inference (Ollama), libvirt desktops |
| **VDI host** | ThinkPad T14 Gen 2, tainted for LocumView desktops only |

Alongside them: an openSUSE Leap 16.0 dev box for LocumView's SUSE variant, Debian laptops for Catalyst, and a Raspberry Pi 2 on Alpine for C and Rust learning.

**How it runs:**
- Public services only through an outbound Cloudflare Tunnel; no open inbound ports. Private access over Tailscale.
- Red Hat IdM for identity and an internal CA, Keycloak for SSO and MFA, mutual TLS for the clinical EHR.
- Gitea with Gitea Actions CI on the cluster, mirroring public repos to GitHub and GitLab.
- Nightly restic backups of every node to two independent repositories (the other node and offsite cloud storage), with database dumps instead of raw files and email alerting.
- Prometheus and Alertmanager monitoring; nftables, CrowdSec and AdGuard Home at the network layer.
- Local AI: Open WebUI over Ollama on the GPU worker, used by my coding agents and assistants.

**Where it's going:** Proxmox VE as a production hypervisor target, KubeVirt as a learning piece, and an AWS deployment of LocumView alongside the AWS Solutions Architect Associate certification, with CKA after it.

**[k3s-homelab](https://gitlab.com/molszewski423/k3s-homelab)**: the day-one build documentation, including lessons learned. The current infrastructure-as-code repo is private.

---

## Dotfiles & Linux

My machines span several distributions: Debian with GNOME on my main PC, Debian on the server, Fedora on the ThinkPad, and Alpine with KDE on my main laptop for musl exposure.

**[dotfiles](https://gitlab.com/molszewski423/dotfiles)**: the ThinkPad's configuration: Fish, Starship, Kitty, Foot, Alacritty, Sway, Waybar, Wofi and Mako, with a Fedora install script and GNOME setup scripts. Earlier Rocky Linux, Hyprland and Niri configs are kept for history.

**[linux-notes](https://gitlab.com/molszewski423/linux-notes)**: a running log of things worth remembering: hardware quirks, driver fixes and networking gotchas.

---

## Stack

`RHEL 10` · `bootc` · `OpenTofu` · `Ansible` · `OpenSCAP` · `libvirt / KVM`
`Kubernetes / k3s` · `Traefik` · `Gitea Actions` · `Podman` · `cosign` · `SOPS + age`
`Keycloak` · `Red Hat IdM` · `Apache Guacamole` · `Cloudflare Tunnel` · `Tailscale` · `nftables`
`Python` · `FastAPI` · `TypeScript` · `Ollama` · `OpenEMR` · `FHIR / SMART on FHIR`
`PostgreSQL` · `MariaDB` · `restic` · `Prometheus` · `AWS`
`Debian` · `Fedora` · `openSUSE Leap` · `Alpine` · `Sway` · `Fish`
