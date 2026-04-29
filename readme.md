# AI Instructions: Governance & Standard Operating Procedures

## Overview

This repository serves as a centralized library for **Governance and Standard Operating Procedures (SOPs)** tailored for AI-assisted engineering. Its primary purpose is to provide consistent, professional "system instructions" that bridge the gap between on-premise systems administration (Proxmox/Docker) and modern Azure Cloud Data & AI Engineering workflows.

By maintaining these instructions as "Configuration-as-Code," I ensure that every AI-assisted session adheres to high professional standards, utilizes correct industry terminology, and prioritizes Infrastructure-as-Code (Bicep/CLI) implementations.

## Repository Structure

Following professional Azure management patterns, the repository is organized by scope and service:

```text
.
├── README.md                # This file (Project Overview & Landing Zone)
├── specs/
│   └── requirements.md      # Requirements and success criteria for this repo
├── templates/
│   ├── core/                # Global policies applicable to all projects
│   │   └── general-azure-instructions.md
│   ├── data-engineering/    # Specific SOPs for ETL/ELT and Data Lake patterns
│   └── ai-engineering/      # SOPs for LLM deployment and AI infrastructure
└── .gitignore               # Standard environment exclusions
```

## Usage

To use these instructions, copy the contents of the relevant `.md` files into the **System Instructions** or **Project Context** block of your AI assistant (e.g., Gemini, ChatGPT, or Claude).

### Selection Strategy:

* **Global Context:** Always include `templates/core/general-azure-instructions.md`.
* **Project Specific:** Append the relevant template from `data-engineering/` or `ai-engineering/` based on the task at hand.

## Core Technical Standards

As defined in our core governance:
* **Documentation First:** Every project repository must begin with a `specs/requirements.md`.
* **IaC Priority:** Azure CLI and Bicep are preferred over manual Portal configurations.
* **Peer Review Tone:** Interactions are treated as professional code reviews, focusing on modularity and cost-efficiency.
* **Vocabulary Alignment:** Instructions mandate a "Translation Layer" to map academic/homelab concepts to Azure Enterprise standards.

## Contribution & Versioning

This repository is version-controlled to track improvements in prompting strategies and updates to Azure best practices. Changes to global policies should be documented in the commit history to maintain an "Audit Trail" of governance evolution.

* **Professional Branding**: Instead of calling it an "Instructions Repo," it is labeled as a **Governance & Standard Operating Procedures (SOP) Library**. This aligns with corporate Azure terminology where standardizing workflows is a key part of "Enterprise Scale".
* 
* **The "Landing Zone" Concept**: The overview acts as a "Landing Zone," clearly stating the intent to bridge your Proxmox/academic background with professional Azure standards.
* 
* **Selection Strategy**: I included a section on how to "mix and match" your instruction files (Global Context + Project Specific), which prepares you for a modular setup as you build out more templates.
* 
* **Self-Referential Standards**: It explicitly mentions your rule about starting every repo with a `specs/requirements.md`.

### Recommended Next Steps:
1.  **Initialize the Repo**:
    ```bash
    git init
    git add .
    git commit -m "Initial commit: Governance and Core Azure SOPs"
    ```
2.  **Modularize**: Move your `general-azure-instructions.md` into a `templates/core/` folder as suggested in the structure to make room for future service-specific instructions (like `databricks-standards.md` or `bicep-patterns.md`).
3.  **Draft the Requirements**: Since your rule is that every repo needs a `specs/requirements.md`, would you like to draft one for *this* repository now? It would define exactly what makes a "good" instruction file for your workflow.