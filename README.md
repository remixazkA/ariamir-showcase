<h1>
  <img src="media/ariamir-portfolio-clean.png" alt="Ariamir — Your world. Your way. — Nebrae Collective" width="1600">
</h1>

**Run a model on your computer, work with your project files and check the sources behind an answer.**

Ariamir brings conversations, documents, project knowledge and supervised tools into one desktop workspace. You choose the model, decide which tools a project can use and review proposed actions. Teams can also explore a separate [Ariamir Server pilot](docs/ariamir-server.md) to share computing power or work together on a project.

**31 December 2026 · Desktop 0.19 in development · Windows server pilot**

[December tour](docs/whats-new-2026-12.md) · [Ariamir Server](docs/ariamir-server.md) · [Current status](docs/current-status.md) · [Capabilities](docs/capabilities.md) · [Roadmap](docs/roadmap.md) · [Hardware Lab](docs/hardware-lab.md) · [Collaborate](partners/README.md) · [nebrae.com](https://nebrae.com)

[![Ariamir Desktop showing a photography exhibition budget, an itemized table and a follow-up question about a contingency fund](media/screenshots/2026-12/desktop-chat.png)](docs/whats-new-2026-12.md)

*Desktop in the Midnight theme. This example uses a fictional studio and a prepared conversation. The [December tour](docs/whats-new-2026-12.md) distinguishes interface examples from sessions with a running model.*

## What changed in December

| What you want to do | Where to start |
| --- | --- |
| **Choose a local model** | [First launch](docs/whats-new-2026-12.md#choose-a-model) shows the device, available memory, model variants and download size. You can skip the download. |
| **Check an answer** | [Review sources](docs/whats-new-2026-12.md#review-sources) in the browser or open the exact document revision attached to a shared conversation. |
| **Share a model** | [Inference mode](docs/ariamir-server.md#inference) lets a workstation use a model on a central computer while keeping a personal conversation history. |
| **Work on a shared file** | [Organization mode](docs/ariamir-server.md#organization) adds project access, shared conversations and versioned text documents. |

[![Ariamir Server showing the Fiscal project and the answer to a question about version two of a budget](media/screenshots/2026-12/server-budget.png)](docs/ariamir-server.md)

*Ariamir Server pilot. A local CPU model answered from the second revision of a fictional budget. The interface asks the reader to verify the amount. [Follow the example](docs/ariamir-server.md#check-a-revision).*

This repository documents development work. It contains no desktop or server installer. The [status page](docs/current-status.md) describes the scope of the trials and outstanding checks.

## What “0.19” means

**0.19 is Ariamir's pre-1.0 development line.** It identifies a stage in the product's evolution, with implemented functionality and ongoing integration work. It is not a completion percentage or an announcement of a stable public release.

By this stage, Ariamir's scope extends across:

- **Models and tools:** model management, Fabric coordination and supported supervised actions.
- **Project knowledge:** connected notes, source-aware retrieval and the Graph Workspace.
- **Documents and code:** analysis, artifact preparation and supported development workflows.
- **An extensible workspace:** business modules, project data, access controls, installation, updates and supported recovery.

The 0.19 program builds on that foundation to modernize selected capabilities and validate their integration. Availability and validation depend on the build and configuration; the [dated status](docs/current-status.md) and [roadmap](docs/roadmap.md) explain the remaining work.

### Project origin and development

Gabriel Vázquez conceived Ariamir and carried out almost all of its design and development up to the 0.19 line, using AI-assisted development. As Ariamir's scope grew and came to cover much of the area addressed by AAOS, the two projects were unified. The combined project continues collaboratively within Nebrae Collective.

This development history describes the original contribution and subsequent unification. It does not mean that the entire 0.19 modernization program has completed validation.

## The modernization and integration program

**The goal is to improve Ariamir without making users start over.** We are modernizing the product capability by capability, preserving supported workflows and project data while making it easier to integrate suitable AI tools and extend the workspace.

The work builds on the 0.19 business-module platform: focused views, project data, controlled access, integrations and lifecycle support. It introduces Python selectively where there is a demonstrated benefit, while retaining existing implementations that continue to serve the product well.

Three commitments guide the program:

- **Preserve continuity.** Changes must keep supported behaviour, permissions and project data usable, with tested recovery.
- **Measure the benefit.** Assess quality, responsiveness, memory and context use across complete tasks before adopting a replacement.
- **Expand in stages.** Validate integration and a real workload first, then broaden adoption and prepare selected macOS and Linux support.

| Status | What it means today |
| --- | --- |
| **Implemented in development builds** | Business-module installation and updates, project data and access controls, backup/retirement options, assistant proposals, Knowledge and supervised tools. Availability depends on the build and configuration. |
| **Completed — representative integration** | A representative extension built through the new development path was integrated and accepted, including a 24-hour continuous run. |
| **In progress — real workload pilot** | Preparing a real AI workload as a capability on the new path, while hardening the integrated release. |
| **Planned next stages** | Selective adoption across capabilities, integrated hardening, a portable foundation, macOS/Linux enablement and public beta. |

The representative integration is complete; broad migration has not finished. Read the [public plan](docs/modernization-plan.md) for the purpose and scope, or the [dated status](docs/current-status.md) for current limits.

## Roadmap at a glance

| Release theme | Intended outcome | Status |
| --- | --- | --- |
| **0.19 · Modernization and integration** | Evolve selected capabilities while preserving the experience, data and control users rely on. | In development |
| **0.20 · Portable foundation** | Remove remaining assumptions that tie the core to Windows. | Planned; preparation underway |
| **0.21 · macOS and Linux** | Validate clean installs and core workflows on selected real configurations. | Planned |
| **0.22 · Public beta** | Test sustained third-party use and stabilize documented integrations. | Planned |
| **1.0 RC → 1.0 stable** | Deliver a supported, recoverable and extensible workspace. | Target |

These are release themes, not delivery dates or announcements of availability. The [full roadmap](docs/roadmap.md) explains the work and completion criteria for every stage.

## What you can do with Ariamir

These capabilities exist in development builds. The table describes their purpose and the work still needed, rather than promising universal availability.

| Area | Practical value | Current boundary |
| --- | --- | --- |
| **Knowledge and Graph Workspace** | Find project notes and sources, follow relationships and inspect supporting context. | Retrieval, scale, synchronization and accessibility remain under validation. |
| **Documents and code** | Read source material, prepare reports, explore code and review changes. | Output accuracy, layout and complete workflows still need QA. |
| **Assistant proposals** | Review a suggested next step before deciding what to do. | Accepting a proposal creates a plan; execution requires separate authorization. |
| **Business modules** | Add focused tools with their own workspace views and project data. | Implemented in 0.19 candidates; the platform transformation and real-module acceptance continue. |
| **Models and Fabric** | Coordinate models, tools and available compute for a task. | Capacity depends on hardware and workload; cloud inference is optional and explicitly selected. |
| **Browser, desktop and integrations** | Work through supported tools, configured services and compatible MCP clients. | Coverage, account setup and permissions vary; integration is not universal computer control. |
| **Continuity and recovery** | Keep project context, inspect progress and use supported backup/update workflows. | Recovery is tested within stated boundaries; a stable release remains pending. |

Explore the [full capability catalog](docs/capabilities.md) and [public product overview](docs/overview.md).

## Inside Ariamir — the new interface

### Personal workspace

<p>
  <a href="media/screenshots/2026-12/desktop-permissions.png"><img src="media/screenshots/2026-12/desktop-permissions.png" alt="Check the permissions for the active project" width="49%"></a>
  <a href="media/screenshots/2026-12/desktop-style.png"><img src="media/screenshots/2026-12/desktop-style.png" alt="Choose reply length and tone for the conversation" width="49%"></a>
</p>

*Two controls in the same example conversation. Project permissions determine when Ariamir asks for approval. Reply preferences change how it presents the answer.*

### Shared projects in Desktop

<p>
  <a href="media/screenshots/2026-12/desktop-project.png"><img src="media/screenshots/2026-12/desktop-project.png" alt="A fictional studio's installation schedule open in the shared project" width="49%"></a>
  <a href="media/screenshots/2026-12/desktop-source.png"><img src="media/screenshots/2026-12/desktop-source.png" alt="The answer about the city and time with a link to the source version" width="49%"></a>
</p>

*Where and when does the crew start? In the Desktop organization pilot a CPU model read the example schedule and answered Lugo, 09:00. [Inspect the source and answer](docs/whats-new-2026-12.md#open-a-shared-project).*

### Agent Fabric

Fabric divides tasks among roles such as programmer, reviewer and researcher. The [November design archive](docs/interface-tour.md#fabric) shows the role editor. The [terminal agent proposal](docs/whats-new-2026-12.md#terminal-agents) explores how an external assistant could take part with project-specific permission.

### Modular and configurable

Choose a model and device in [first launch](docs/whats-new-2026-12.md#choose-a-model), then configure the [tools and modules](docs/capabilities.md) your project needs. For teams, the [server pilot](docs/ariamir-server.md) has separate settings for published model profiles and project access.

[Full December gallery](docs/whats-new-2026-12.md) · [November prototype gallery](docs/interface-tour.md) · [Earlier updates](docs/whats-new-2026-11.md)

## AAOS — a virtual office for training and evaluation

AAOS is a simulated company with 154 synthetic people, used as a training and evaluation environment for Ariamir. Ariamir takes a seat and is intended to see only what the person in that role would see. The environment is still in development; full application integration and effective assistance during a working day remain to be validated.

![Overview of the simulated AAOS virtual office](media/screenshots/aaos-office-overview.png)

[Explore the AAOS public showcase](https://github.com/remixazkA/aaos-gym).

## How the code is reviewed — SuperMoE

Besides its automated tests, Ariamir's code is reviewed by **SuperMoE**, our multi-model review panel (a research tool, in development). Several open-weight models answer the same question about the code blind, every quote they cite is checked against the real files, and the panel itself is measured on whether it finds real defects.

In a 19 November 2026 evaluation with 28 planted defects and eight untouched controls, a single reviewer found 20 defects with no false alarms. Three reviewers voting together found 24, with one false alarm and one disputed finding. The group used 71 GPU-seconds per round compared with 56 for a single reviewer. The [SuperMoE showcase](https://github.com/remixazkA/supermoe-showcase) describes the method, data and limits.

## The Nebrae Collective website

[nebrae.com](https://nebrae.com) presents Ariamir as a journey through a living neural network. Each chapter opens from a glass panel into an interactive world of its own, and the journey ends in a laboratory where the network keeps growing.

<p align="center">
  <a href="media/website/nebrae-chapters.jpg"><img src="media/website/nebrae-chapters.jpg" alt="Nebrae website: glass panels for the Memory, Knowledge and Creation chapters inside the neural network" width="49%"></a>
  <a href="media/website/nebrae-closing.jpg"><img src="media/website/nebrae-closing.jpg" alt="Nebrae website: closing scene with the laboratory vessels and the neural network" width="49%"></a>
</p>

*Captured from nebrae.com on 16 October 2026. The website presents the project; it is not the application.*

## Knowledge that stays connected to its sources

Knowledge gives project notes, documents, decisions and relationships a durable home. Graph Workspace makes those connections explorable. Source references help a person assess an answer; finding a note does not make its contents true.

Memory serves a different purpose: conversational continuity and preferences. Knowledge Learning prepares changes for review. Neither repeated retrieval nor a generated answer is a substitute for independent evidence.

[Explore Knowledge, Graph Workspace and learning](docs/knowledge.md).

## Illustrative workflows

These are fictional examples of intended user experience, not recorded demonstrations.

| Situation | Illustrative experience | Human checkpoint |
| --- | --- | --- |
| Prepare a project brief | Find relevant sources, inspect references and draft a report. | Review the claims and document before sharing. |
| Decide the next step | Ask for help, inspect a proposal and correct or accept it. | Authorize an operation separately if execution is wanted. |
| Extend a workspace | Add a suitable business module and work with its project data. | Review access and update/recovery options; actual module availability varies. |

## Hardware Compatibility Lab

The published reference workstation uses an Intel Core i7-12700KF, NVIDIA GeForce RTX 4080 16 GB, 32 GB RAM and Windows 11 x64; development builds currently target Windows 11. It is a development baseline, not a minimum specification or a performance guarantee.

The lab's scope includes compatibility, latency, memory pressure and workload suitability. FPGA and other accelerator work remains exploratory. No completed FPGA backend or unpublished performance result is claimed here.

[Hardware Lab](docs/hardware-lab.md) · [Benchmark methodology](benchmarks/README.md)

## Public scope

This repository is Ariamir's public showcase. It contains product descriptions, interface previews, roadmap and hardware-validation material. It does not distribute the application, proprietary source or internal architecture.

Public descriptions focus on what people can do and what remains to be validated. Private plans, contracts, prompts, routing and permission logic, credentials, customer data and operational records remain outside this repository. See the [disclosure policy](docs/public-disclosure-policy.md) and [public system overview](docs/architecture-overview.md).

## Follow the work or collaborate

We are developing evaluation methods for programming tasks and simulated office work. We welcome research and compute partners for systematic, reproducible campaigns with more variants and repetitions than the lab hardware allows.

- Visit [nebrae.com](https://nebrae.com), Nebrae Collective's interactive website.
- Follow the [dated status](docs/current-status.md), [changelog](CHANGELOG.md) and [roadmap](docs/roadmap.md).
- See [contribution guidance](CONTRIBUTING.md) for documentation and compatibility feedback.
- Explore [hardware evaluation and validation partnerships](partners/README.md).

We tested the [Windows server pilot](docs/ariamir-server.md) in the lab. Wider enterprise deployment and Android support remain exploratory. Public release readiness and repeatable performance measurements still require work.

The showcase is not an open-source release of Ariamir. See the [license](LICENSE).
