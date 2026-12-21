# OpenAN

**Open Autonomous Networks for Telecom**

[![LFN Candidate](https://img.shields.io/badge/LF_Networking-Candidate_Project-blue)](https://lfnetworking.org)
[![License](https://img.shields.io/badge/License-Apache_2.0-green.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Website](https://img.shields.io/badge/Website-openan.dev-orange)](https://openan.dev)
[![Zulip](https://img.shields.io/badge/Chat-Zulip-blueviolet)](https://linuxfoundation.zulipchat.com)

OpenAN is an open, vendor-neutral framework for end-to-end autonomous networks. It accelerates cross-layer, cross-domain integration of telecom-specific agents and enables multi-agent collaboration so global operators can deploy autonomous networks with efficient orchestration and interaction.

OpenAN is a candidate project under [LF Networking](https://lfnetworking.org), a Linux Foundation initiative.

## Mission

OpenAN brings operators, vendors, and innovators of the telecom industry together around shared standards, shared skills, and a shared roadmap toward Autonomous Networks Level 5. The project provides open source implementations of the core components needed for telecom-grade multi-agent collaboration, grounded in industry standards including A2A-T, SPG, and intent APIs.

## Get Started

- Follow the Quick Start to deploy OpenAN ([English](https://github.com/project-openan/docs/blob/main/en/quick_start.md) · [中文](https://github.com/project-openan/docs/blob/main/zh/%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8.md)). The [openan-installation](https://github.com/project-openan/openan-installation) [v1.2.0 release](https://github.com/project-openan/openan-installation/releases/tag/v1.2.0) provides binary, Kubernetes, and offline Docker Compose installation tooling.
- The latest OpenAN release is **2026 Winter**. See the release notes for component versions and downloads ([English](https://github.com/project-openan/docs/blob/main/en/release_notes.md) · [中文](https://github.com/project-openan/docs/blob/main/zh/%E5%8F%91%E8%A1%8C%E8%AF%B4%E6%98%8E.md)).
- Read the [OpenAN Technical White Paper](https://openan.dev/news/2026-12-17-openan-technical-white-paper-2026.html) for the reference architecture and 2027 roadmap.

## Components

| Component | Repositories | Release | Description |
|---|---|---|---|
| **Registry Center** | [registry-center](https://github.com/project-openan/registry-center) | [v1.2.0](https://github.com/project-openan/registry-center/releases/tag/v1.2.0) | Registers and discovers AgentCards and manages approval, publishing, and agent health. |
| **Orchestration Center** | [orchestration-center](https://github.com/project-openan/orchestration-center) | [v1.2.0](https://github.com/project-openan/orchestration-center/releases/tag/v1.2.0) | Designs, validates, and dispatches multi-agent workflows and records execution results. |
| **Unified Portal** | [openan-portal](https://github.com/project-openan/openan-portal) | [v1.2.0](https://github.com/project-openan/openan-portal/releases/tag/v1.2.0) | Provides a shared web interface for agent management, workflow design, execution replay, and observability. |
| **Knowledge Service** | [knowledge-service](https://github.com/project-openan/knowledge-service) | [v1.0.0](https://github.com/project-openan/knowledge-service/releases/tag/v1.0.0) | Provides document and graph knowledge bases, retrieval workflows, and question answering. |
| **Observation Center** | [observability-center](https://github.com/project-openan/observability-center) | [v1.0.0](https://github.com/project-openan/observability-center/releases/tag/v1.0.0) | Provides a Portal plugin and query service for inspecting workflow runs, traces, metrics, and logs. |
| **A2A-T SDK** | [Python](https://github.com/project-openan/a2a-t-sdk-python) · [Java](https://github.com/project-openan/a2a-t-sdk-java) | [Python v1.2.3](https://github.com/project-openan/a2a-t-sdk-python/releases/tag/v1.2.3) · [Java v1.2.3](https://github.com/project-openan/a2a-t-sdk-java/releases/tag/v1.2.3) | Implements the A2A-T protocol extensions for telecom agent collaboration. |
| **Workflow Engine SDK** | [Python](https://github.com/project-openan/workflow-engine-sdk-python) · [Java](https://github.com/project-openan/workflow-engine-sdk-java) | [Python v1.0.0](https://github.com/project-openan/workflow-engine-sdk-python/releases/tag/v1.0.0) · [Java v1.0.0](https://github.com/project-openan/workflow-engine-sdk-java/releases/tag/v1.0.0) | Embeds workflow execution in applications, including parallel scheduling, A2A-T calls, and execution reporting. |
| **Observability SDK (Java)** | [observability-sdk-java](https://github.com/project-openan/observability-sdk-java) | [v1.0.0](https://github.com/project-openan/observability-sdk-java/releases/tag/v1.0.0) | Instruments agents and workflows and exports traces, metrics, and logs through OpenTelemetry. |

## Project Resources

- [Documentation](https://github.com/project-openan/docs) includes the Quick Start, release notes, and links to component guides.
- [A2A-T prompt templates](https://github.com/project-openan/a2a-t-prompt-templates-spec/tree/main/templates) provide structured prompt definitions for telecom scenarios.
- [Demos](https://github.com/project-openan/openan-demo) provide telecom scenario examples and the OpenAN playground.
- [Integration tests](https://github.com/project-openan/integration-test) provide test plans, test cases, and evaluation reports for end-to-end validation.
- The [Python](https://github.com/project-openan/observability-sdk-python) and [TypeScript](https://github.com/project-openan/observability-sdk-ts) Observability SDK repositories provide additional language implementations.

## A2A-T Extensions

A2A-T extends the A2A protocol with four telecom-grade primitives:

- **Task-T Schema** : Structured task definitions that eliminate ambiguity in inter-agent requests
- **Notification-T Eventing** : Network event subscription and publication optimized for telecom O&M data patterns
- **Negotiation-T Control** : Structured negotiation between agents to resolve ambiguity and confirm feasibility
- **Authorization-T Security** : Dynamic security with agent card limitations and explicit authorization before network-changing operations

## Roadmap

| Milestone | Timeframe | Description |
|---|---|---|
| Kickoff | March 2026 (MWC Barcelona) | China Mobile and Huawei announce OpenAN |
| Seed Code and LFN Donation | June 2026 (DTW Copenhagen) | A2A-T SDK, Registry Center, and Orchestration Center are open sourced and donated to LF Networking |
| Launch Innovations | December 2026 (TM Forum IHPP) | Scenario solution packages and additional contributors |
| OpenAN 2026 Winter | December 2026 | Releases OpenAN 26 Winter with new components and features |
| Commercial Verification | 2027 | Ongoing maintenance and commercial verification of OpenAN deployments |

## Community

- **Website**: [openan.dev](https://openan.dev)
- **Zulip**: Real-time discussion on the [LF Zulip](https://linuxfoundation.zulipchat.com) in `#lfn-openan-discussion`, `#lfn-openan-support`, and `#lfn-openan-tsc`
- **Mailing Lists**: [lists.openan.dev](https://lists.openan.dev)
- **Wiki**: [OpenAN Confluence space](https://lf-networking.atlassian.net/wiki/spaces/OpenAN/overview)
- **Meetings**: All public meetings are on the [Community Meeting Calendar](https://zoom-lfx.platform.linuxfoundation.org/meetings/openan?view=week). To request a new meeting, email [support@lfnetworking.org](mailto:support@lfnetworking.org) with the meeting name, its committee, working group, or SIG (if any), the cadence, and the time, including the time zone (UTC, PT, etc.)

## Governance

OpenAN is governed by its community under the OpenAN Technical Charter:

- The **Technical Steering Committee (TSC)** guides the project's technical direction
- The **Adopter Advisory Committee (AAC)** provides advisory input on market requirements, use cases, and ecosystem engagement

Details are in the [governance](https://github.com/project-openan/governance) repository. Each repository lists its maintainers in its MAINTAINERS.md file.

## Founding Contributors

- **China Mobile** : Kickoff partner
- **Huawei** : Kickoff partner

The full startup TSC roster is listed in [CONTRIBUTING.md](https://github.com/project-openan/.github/blob/main/CONTRIBUTING.md).

## Contributing

Contributions are welcome under the Apache 2.0 license. See [CONTRIBUTING.md](https://github.com/project-openan/.github/blob/main/CONTRIBUTING.md) for the contribution process, DCO sign-off requirements, and CLA details. The best way to get started is to join the Zulip channels and the mailing lists, then pick up an open issue in one of the component repositories.

## License

OpenAN is licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## Links

- [OpenAN Website](https://openan.dev)
- [LF Networking](https://lfnetworking.org)
- [LFN Charter](https://lfnetworking.org/wp-content/uploads/sites/7/2022/04/LF-Networking-Fund-Charter-updated-2020-04-29.pdf)
- [Contact](mailto:info@lfnetworking.org)
