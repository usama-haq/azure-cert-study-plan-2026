# Azure Certification Study Plan — Aug 2026

**Path:** AZ-104 → AI-200 → AZ-305  
**Profile:** 10+ years .NET, Azure DevOps, VMs, Python (Coursera IT Automation), Linux  
**Study time:** Mostly office; light review at home  
**Discount:** Microsoft partner 50% on certification exams

---

## Important timing note

**AZ-204 retired 31 July 2026.** The developer path is now **AI-200** (Azure AI Cloud Developer Associate), not AZ-204.

| Track | Exams | Your edge | Main gaps |
|-------|-------|-----------|-----------|
| **Developer** | **AI-200** | APIs, App Services, Key Vault, DevOps CI/CD | Containers (ACR/AKS/Container Apps), vector DBs/RAG, OpenTelemetry/KQL |
| **Solution Architect** | **AZ-104** → **AZ-305** | VMs, operational mindset, DevOps | VNet design, Entra ID, governance, HA/DR design, case-study thinking |

**AZ-305 requires AZ-104** before you earn the Solutions Architect Expert title.

---

## Recommended sequence

```mermaid
flowchart LR
    A[Aug–Sep 2026: AZ-104] --> B[Oct–Nov 2026: AI-200]
    A --> C[Dec 2026–Jan 2027: AZ-305]
```

**Why AZ-104 first**

- Unlocks the architect path (AZ-305).
- VM experience maps well to compute, storage, and networking.
- AZ-104 fundamentals also help AI-200 (Key Vault, monitoring, identity).

---

## August 2026 — week-by-week (AZ-104 focus)

Assume **~12–15 hours/week** (mostly office; **~2 hours/week at home** for review/flashcards).

### Week 1 (4–10 Aug) — Identity, governance, subscriptions

| Where | Hours | Focus |
|-------|-------|--------|
| **Office** | 8–10h | [AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104) — Domains: identity, governance |
| **Home** | 1–2h | Review Entra ID concepts, RBAC, Management Groups |

**Topics:** Entra ID users/groups, RBAC, Azure Policy, resource locks, tags, Cost Management, subscriptions.

**Lab (office):** Create a resource group, assign RBAC, apply a Policy, set up a budget alert.

---

### Week 2 (11–17 Aug) — Storage & compute

| Where | Hours | Focus |
|-------|-------|--------|
| **Office** | 8–10h | Storage accounts, VMs, disks, availability sets/zones |
| **Home** | 1–2h | Compare storage tiers (Hot/Cool/Archive), disk types |

**Topics:** Blob/file/queue/table storage, VM sizing, managed disks, snapshots, scale sets, Azure Backup basics.

**Lab:** Deploy a Windows/Linux VM, attach disks, configure backup, create a storage account with lifecycle rules.

---

### Week 3 (18–24 Aug) — Networking & monitoring

| Where | Hours | Focus |
|-------|-------|--------|
| **Office** | 8–10h | VNets, NSGs, peering, Load Balancer, App Gateway, Monitor |
| **Home** | 1–2h | Draw your own VNet diagram from memory |

**Topics:** VNet/subnet design, NSG rules, VNet peering, public vs private endpoints, Azure Monitor, Log Analytics, alerts.

**Lab:** Multi-subnet VNet, NSG rules, deploy a VM behind a Load Balancer, create an alert rule.

---

### Week 4 (25–31 Aug) — Exam prep & sit AZ-104

| Where | Hours | Focus |
|-------|-------|--------|
| **Office** | 6–8h | Practice assessments, weak-area review, case studies |
| **Home** | 1h | Exam sandbox walkthrough |

**Actions:**

1. Take the [AZ-104 practice assessment](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/) until you consistently score **>80%**.
2. Book the exam for **28–31 August** (use partner voucher).
3. Day before: review networking + identity only (no new topics).

---

## After August (full dual-track roadmap)

| Month | Exam | Hours/week | Notes |
|-------|------|------------|-------|
| **Sep 2026** | **AZ-104** (if not done in Aug) | 12–15h | Complete any remaining domains + labs |
| **Oct–Nov 2026** | **AI-200** | 12–15h | Containers, RAG on Cosmos/PostgreSQL/Redis, OpenTelemetry + KQL |
| **Dec 2026–Jan 2027** | **AZ-305** | 15–20h | Heavy case-study practice; design for HA, DR, cost, security |
| **Ongoing** | Renewals | 1h/year | Free renewal assessments on Microsoft Learn |

---

## Using your Microsoft partner 50% discount

1. **Claim vouchers early** from your org's Partner Center / benefits page (often limited per fiscal year).
2. **Typical cost:** ~$165 USD per associate exam → **~$82 with 50% off**.
3. **Budget for 3 exams:** AZ-104, AI-200, AZ-305 → **~$250 total** with discount (vs ~$500 full price).
4. Ask your **Partner Admin** whether you also have:
   - Free instructor-led training weeks
   - ESI (Enterprise Skills Initiative) access
   - Virtual Training Day vouchers
5. **Book exams 2–3 weeks ahead** via Pearson VUE; use the voucher code at checkout.

---

## Office vs home — how to split time

| Activity | Office (primary) | Home (secondary) |
|----------|------------------|------------------|
| Hands-on labs | ✅ Best use of time | Skip unless motivated |
| Microsoft Learn modules | ✅ | — |
| Practice exams | ✅ | — |
| Flashcards / review | — | ✅ 20–30 min sessions |
| Exam sandbox | ✅ once | — |

**Office tip:** Block **90-minute focus blocks** (e.g. 2–3 per week). Use a free Azure subscription or Visual Studio subscriber credits for labs.

---

## What to skip

- **AZ-900** — optional; your experience likely covers it. Take only if a voucher is free and you want a quick win.
- **AZ-204** — retired; do not pursue.
- Cramming multiple exams in August — high fail risk and wasted vouchers.

---

## Success checklist for 31 August 2026

- [ ] AZ-104 booked and voucher applied
- [ ] All four AZ-104 domains covered with hands-on labs
- [ ] Practice assessment score consistently >80%
- [ ] AI-200 study guide skimmed; one container + one messaging lab done
- [ ] September AZ-305 study block on calendar

---

# Study Resources by Topic

**Language priority:** English (1st) · Urdu/Pakistan (2nd, concept reinforcement only)  
**Exam language:** English only — always verify against the **April 2026** skills outline.

---

## Universal (all 3 exams)

| Resource | Link | Use for |
|----------|------|---------|
| Exam sandbox (UI practice) | https://go.microsoft.com/fwlink/?linkid=2226877 | Question types before each exam |
| Certification renewal (free yearly) | https://learn.microsoft.com/en-us/credentials/certifications/renew-your-microsoft-certification | After you pass |
| Partner 50% vouchers | Your org Partner Center / benefits page | Book exams early |
| Microsoft Q&A | https://learn.microsoft.com/en-us/answers/tags/133/azure | Stuck on a topic |

---

# Phase 1: AZ-104 (Azure Administrator)

**Target:** Aug–Sep 2026  
**Exam page:** https://learn.microsoft.com/en-us/credentials/certifications/exams/az-104  
**Study guide (April 2026 outline):** https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104  
**Practice assessment:** https://learn.microsoft.com/en-us/credentials/certifications/exams/az-104/practice/assessment?assessment-type=practice&assessmentId=21

### Official Microsoft Learn paths (do these in order)

| # | Path | Link |
|---|------|------|
| 0 | Prerequisites | https://learn.microsoft.com/en-us/training/paths/az-104-administrator-prerequisites/ |
| 1 | Identities & governance **(20–25%)** | https://learn.microsoft.com/en-us/training/paths/az-104-manage-identities-governance/ |
| 2 | Storage **(15–20%)** | https://learn.microsoft.com/en-us/training/paths/az-104-manage-storage/ |
| 3 | Compute **(20–25%)** | https://learn.microsoft.com/en-us/training/paths/az-104-manage-compute-resources/ |
| 4 | Networking **(15–20%)** | https://learn.microsoft.com/en-us/training/paths/az-104-manage-virtual-networks/ |
| 5 | Monitor & backup **(10–15%)** | https://learn.microsoft.com/en-us/training/paths/az-104-monitor-backup-resources/ |

### Hands-on labs (office — non-negotiable)

| Resource | Link |
|----------|------|
| Official lab index (HTML) | https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/ |
| GitHub repo | https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator |
| Interactive lab simulations | https://mslabs.cloudguides.com/guides/AZ-104%20Exam%20Guide%20-%20Microsoft%20Azure%20Administrator |

**Lab-to-topic map:**

| Topic | Lab |
|-------|-----|
| Entra ID users/groups | [Lab 01](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_01-Manage_Entra_ID_Identities.html) |
| Subscriptions, RBAC | [Lab 02a](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_02a_Manage_Subscriptions_and_RBAC_Entra.html) |
| Azure Policy, governance | [Lab 02b](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_02b-Manage_Governance_via_Azure_Policy.html) |
| ARM templates / Bicep | [Lab 03b](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_03b-Manage_Azure_Resources_by_Using_ARM_Templates.html) |
| VNets, subnets, NSGs | [Lab 04](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_04-Implement_Virtual_Networking.html) |
| VNet peering, VPN basics | [Lab 05](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_05-Implement_Intersite_Connectivity.html) |
| Load Balancer, App Gateway, DNS | [Lab 06](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_06-Implement_Network_Traffic_Management.html) |
| Storage accounts, blobs, files | [Lab 07](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_07-Manage_Azure_Storage.html) |
| VMs, disks, availability | [Lab 08](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_08-Manage_Virtual_Machines.html) |
| App Service | [Lab 09a](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_09a-Implement_Web_Apps.html) |
| Container Instances | [Lab 09b](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_09b-Implement_Azure_Container_Instances.html) |
| **Container Apps** (April 2026) | [Lab 09c](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_09c-Implement-Azure-Container-Apps.html) |
| Backup, Site Recovery | [Lab 10](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_10-Implement_Data_Protection.html) |
| Azure Monitor, alerts, KQL | [Lab 11](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_11-Implement_Monitoring.html) |

---

## AZ-104 — by topic

### 1. Identities & governance (20–25%) — highest weight

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **MS Learn** | [Learning path](https://learn.microsoft.com/en-us/training/paths/az-104-manage-identities-governance/) | — |
| **Docs** | [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/) · [RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/) · [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/) · [Management groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview) | — |
| **Video (official)** | [Exam Readiness Zone — Ep 1 of 5](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-az-104-manage-azure-identities-and-governance-1-of-5) | — |
| **Video (YouTube)** | [John Savill — AZ-104 Study List](https://www.youtube.com/playlist?list=PLlVtbbG169nGlGPWs9xaLKT1KfwqREHbs) | [Urdu IT Academy — Entra ID / permissions](https://www.urduitacademy.com/courses/videos/60) (AZ-103 era) |
| **Cheat sheet** | [Tim Warner AZ-104 cheat sheet](https://github.com/timothywarner/az104/blob/main/quick-reference/az104-cheat-sheet.md) | — |

### 2. Storage (15–20%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **MS Learn** | [Learning path](https://learn.microsoft.com/en-us/training/paths/az-104-manage-storage/) | — |
| **Docs** | [Storage accounts](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-overview) · [Blob tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) · [Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction) · [SAS tokens](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) | — |
| **Video (official)** | [Exam Readiness Zone — Ep 2 of 5](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-az-104-implement-and-manage-storage-2-of-5) | [Urdu IT Academy — Storage (Lec 9–10)](https://www.urduitacademy.com/courses/videos/60) |
| **Video (YouTube)** | [John Savill Study List](https://www.youtube.com/playlist?list=PLlVtbbG169nGlGPWs9xaLKT1KfwqREHbs) | — |
| **Hands-on** | [Lab 07](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_07-Manage_Azure_Storage.html) | — |

### 3. Compute — VMs, App Service, containers (20–25%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **MS Learn** | [Learning path](https://learn.microsoft.com/en-us/training/paths/az-104-manage-compute-resources/) | — |
| **Docs** | [VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/) · [VM Scale Sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/) · [App Service](https://learn.microsoft.com/en-us/azure/app-service/) · [Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/) · [Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/) | — |
| **Video (official)** | [Exam Readiness Zone — Ep 3 of 5](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-az-104-deploy-and-manage-azure-compute-resources-3-of-5) | [Urdu IT Academy — VMs (Lec 11–12)](https://www.urduitacademy.com/courses/videos/60) |
| **Video (YouTube)** | [AZ-104 Zero to Hero 2024 playlist](https://www.youtube.com/playlist?list=PLeqch-0_f39EHFSfMsRsk9F_TAPjsQbXV) — *Hindi, widely used in PK* | Same playlist |
| **Hands-on** | [Labs 08, 09a, 09b, 09c](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/) | — |

### 4. Virtual networking (15–20%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **MS Learn** | [Learning path](https://learn.microsoft.com/en-us/training/paths/az-104-manage-virtual-networks/) | — |
| **Docs** | [VNets](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) · [NSGs](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) · [Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview) · [Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/) · [App Gateway](https://learn.microsoft.com/en-us/azure/application-gateway/) · [Bastion](https://learn.microsoft.com/en-us/azure/bastion/) · [Private endpoints](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview) | — |
| **Video (official)** | [Exam Readiness Zone — Ep 4 of 5](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-az-104-implement-and-manage-virtual-networking-4-of-5) | [Urdu IT Academy — VNet, NSG, LB (Lec 13–17)](https://www.urduitacademy.com/courses/videos/60) |
| **Video (YouTube)** | [John Savill Study List](https://www.youtube.com/playlist?list=PLlVtbbG169nGlGPWs9xaLKT1KfwqREHbs) | — |
| **Hands-on** | [Labs 04, 05, 06](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/) | — |

### 5. Monitor, backup & maintain (10–15%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **MS Learn** | [Learning path](https://learn.microsoft.com/en-us/training/paths/az-104-monitor-backup-resources/) | — |
| **Docs** | [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/) · [KQL quick reference](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/) · [Azure Backup](https://learn.microsoft.com/en-us/azure/backup/) · [Site Recovery](https://learn.microsoft.com/en-us/azure/site-recovery/) · [Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/) | — |
| **Video (official)** | [Exam Readiness Zone — Ep 5 of 5](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-az-104-monitor-and-maintain-azure-resources-5-of-5) | — |
| **Video (YouTube)** | [John Savill Study Cram v2 (~4 hr final review)](https://www.youtube.com/watch?v=0Knf9nub4-k) · [Whiteboard diagram](https://github.com/johnthebrit/CertificationMaterials) | — |
| **Hands-on** | [Labs 10, 11](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/) | — |

### AZ-104 — exam week extras

| Resource | Link |
|----------|------|
| 4-week study plan (experienced profile) | https://github.com/timothywarner/az104/blob/main/STUDY-PLAN.md |
| Structured notes (GitHub) | https://github.com/abhishekpandaOfficial/AZURE-Zero-To-Hero |
| All Exam Readiness Zone AZ-104 | https://learn.microsoft.com/en-us/shows/exam-readiness-zone/?terms=az-104 |

**Urdu paid (optional):** [Sherdil AZ-104+AZ-500 Urdu](https://elearning.sherdil.org/courses/azure-fundamentals-az104-500) · [OnWire Pakistan](https://onwire.pk/courses/microsoft/)

---

# Phase 2: AI-200 (Azure AI Cloud Developer)

**Target:** Oct–Nov 2026  
**Exam page:** https://learn.microsoft.com/en-us/credentials/certifications/exams/ai-200  
**Study guide:** https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200  
**Certification overview:** https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-cloud-developer-associate/  
**Full course (9 paths, ~120 hrs):** https://learn.microsoft.com/en-us/training/courses/ai-200t00

> Official practice assessment may still be rolling out. Use hands-on labs + study guide as your readiness check. Your **Coursera Python automation** skills map directly here.

### All 9 official learning paths (complete in this order)

| # | Domain | Weight | Learning path |
|---|--------|--------|---------------|
| 1 | Container hosting (ACR, App Service) | 20–25% | https://learn.microsoft.com/en-us/training/paths/implement-container-app-hosting-azure/ |
| 2 | Container Apps (KEDA, revisions) | ↑ | https://learn.microsoft.com/en-us/training/paths/deploy-manage-apps-azure-container-apps/ |
| 3 | AKS deploy & troubleshoot | ↑ | https://learn.microsoft.com/en-us/training/paths/deploy-monitor-apps-azure-kubernetes-service/ |
| 4 | Cosmos DB NoSQL + vectors + RAG | 25–30% | https://learn.microsoft.com/en-us/training/paths/develop-ai-solutions-azure-cosmos-db/ |
| 5 | PostgreSQL + pgvector | ↑ | https://learn.microsoft.com/en-us/training/paths/develop-ai-solutions-azure-database-postgresql/ |
| 6 | Azure Managed Redis (cache + vectors) | ↑ | https://learn.microsoft.com/en-us/training/paths/enhance-ai-solutions-azure-managed-redis/ |
| 7 | Service Bus, Event Grid, Functions | 20–25% | https://learn.microsoft.com/en-us/training/paths/integrate-backend-services-ai-solutions/ |
| 8 | Key Vault + App Configuration | 20–25% | https://learn.microsoft.com/en-us/training/paths/manage-app-secrets-configuration/ |
| 9 | OpenTelemetry + KQL | ↑ | https://learn.microsoft.com/en-us/training/paths/observe-troubleshoot-apps/ |

---

## AI-200 — by topic

### Domain 1: Containerized solutions (20–25%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **MS Learn** | [Container hosting](https://learn.microsoft.com/en-us/training/paths/implement-container-app-hosting-azure/) · [Container Apps](https://learn.microsoft.com/en-us/training/paths/deploy-manage-apps-azure-container-apps/) · [AKS](https://learn.microsoft.com/en-us/training/paths/deploy-monitor-apps-azure-kubernetes-service/) | — |
| **Key modules** | [ACR Tasks lab](https://learn.microsoft.com/en-us/training/modules/store-manage-containers-azure-container-registry/) · [KEDA scaling](https://learn.microsoft.com/en-us/training/modules/scale-containers-azure-container-apps/) · [AKS manifests](https://learn.microsoft.com/en-us/training/modules/deploy-apps-azure-kubernetes-service/) | — |
| **Docs** | [Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/) · [Container Apps scaling/KEDA](https://learn.microsoft.com/en-us/azure/container-apps/scale-app) · [AKS](https://learn.microsoft.com/en-us/azure/aks/) | — |
| **Video** | [John Savill — Containers on Azure](https://www.youtube.com/@NTFAQ/playlists) · [A Guide to Cloud — AI-200 notes](https://www.aguidetocloud.com/cert-tracker/ai-200/) | Very little Urdu AI-200 content yet |
| **Bridge from AZ-104** | [AZ-104 Lab 09c — Container Apps](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_09c-Implement-Azure-Container-Apps.html) | — |

### Domain 2: AI data services — Cosmos, PostgreSQL, Redis (25–30%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **MS Learn** | [Cosmos DB path](https://learn.microsoft.com/en-us/training/paths/develop-ai-solutions-azure-cosmos-db/) · [PostgreSQL/pgvector](https://learn.microsoft.com/en-us/training/paths/develop-ai-solutions-azure-database-postgresql/) · [Managed Redis](https://learn.microsoft.com/en-us/training/paths/enhance-ai-solutions-azure-managed-redis/) | — |
| **Key modules** | [Cosmos vector search](https://learn.microsoft.com/en-us/training/modules/implement-vector-search-azure-cosmos-db-nosql/) · [pgvector](https://learn.microsoft.com/en-us/training/modules/implement-vector-search-azure-database-postgresql/) · [Redis vectors](https://learn.microsoft.com/en-us/training/modules/implement-vector-storage-azure-managed-redis/) | — |
| **Docs** | [Cosmos DB vector search](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/vector-search) · [PostgreSQL pgvector](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/how-to-use-pgvector) · [Azure Managed Redis](https://learn.microsoft.com/en-us/azure/redis/) | — |
| **Video / notes** | [AI-200 Prep — free notes + diagrams](https://ai200prep.com/) | — |
| **Your edge** | Build the **same RAG mini-app 3 times** (Cosmos → Postgres → Redis) using **Python** | — |

### Domain 3: Messaging & serverless (20–25%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **MS Learn** | [Integrate backend services path](https://learn.microsoft.com/en-us/training/paths/integrate-backend-services-ai-solutions/) | — |
| **Key modules** | [Service Bus](https://learn.microsoft.com/en-us/training/modules/queue-process-operations-service-bus/) · [Event Grid](https://learn.microsoft.com/en-us/training/modules/event-driven-workflows-event-grid/) · [Azure Functions](https://learn.microsoft.com/en-us/training/modules/build-backends-azure-functions/) | — |
| **Docs** | [Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/) · [Event Grid](https://learn.microsoft.com/en-us/azure/event-grid/) · [Azure Functions Python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python) | — |
| **Your edge** | Google IT Automation background maps well — build a Function triggered by Service Bus | — |

### Domain 4: Security, config, observability (20–25%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **MS Learn** | [Secrets & config](https://learn.microsoft.com/en-us/training/paths/manage-app-secrets-configuration/) · [Observe & troubleshoot](https://learn.microsoft.com/en-us/training/paths/observe-troubleshoot-apps/) | — |
| **Key modules** | [Key Vault](https://learn.microsoft.com/en-us/training/modules/manage-app-secrets-key-vault/) · [App Configuration](https://learn.microsoft.com/en-us/training/modules/manage-app-settings-app-config/) · [OpenTelemetry](https://learn.microsoft.com/en-us/training/modules/instrument-app-opentelemetry/) · [KQL](https://learn.microsoft.com/en-us/training/modules/analyze-telemetry-logs-metrics/) | — |
| **Docs** | [Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/) · [OpenTelemetry on Azure](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable) | — |
| **Bridge from AZ-104** | [AZ-104 Lab 11 — Monitoring](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_11-Implement_Monitoring.html) | — |

### AI-200 — Python refresher (only if needed)

| Resource | Link |
|----------|------|
| MS Learn — Beginner Python | https://learn.microsoft.com/en-us/training/paths/beginner-python/ |
| Your existing base | Coursera Google IT Automation with Python |

---

# Phase 3: AZ-305 (Solutions Architect Expert)

**Target:** Dec 2026–Jan 2027 (after AZ-104 is active)  
**Exam page:** https://learn.microsoft.com/en-us/credentials/certifications/exams/az-305  
**Study guide (April 2026):** https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305  
**Practice assessment:** https://learn.microsoft.com/en-us/credentials/certifications/exams/az-305/practice/assessment  
**Instructor course outline:** https://learn.microsoft.com/en-us/training/courses/az-305t00

> **Mindset shift:** AZ-305 is **design + case studies**, not portal clicking. Read scenarios and ask: *"Why this service? What's the trade-off?"*

### Architecture bibles (read alongside MS Learn)

| Resource | Link | Why |
|----------|------|-----|
| Azure Architecture Center | https://learn.microsoft.com/en-us/azure/architecture/ | Reference architectures = exam blueprints |
| Browse all architectures | https://learn.microsoft.com/en-us/azure/architecture/browse/ | Case-study patterns |
| Technology choice guides | https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/ | "When to use X vs Y" |
| Well-Architected Framework | https://learn.microsoft.com/en-us/azure/well-architected/ | 5 pillars for every design answer |
| Cloud Adoption Framework | https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ | Landing zones, governance at scale |
| Design patterns | https://learn.microsoft.com/en-us/azure/architecture/patterns/ | Integration, resiliency patterns |

---

## AZ-305 — by topic

### 1. Design identity, governance & monitoring (25–30%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **Video (official)** | [Exam Readiness Zone — Part 1 of 4](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-az-305-01-fy25) | — |
| **Docs** | [Entra ID for architects](https://learn.microsoft.com/en-us/entra/architecture/) · [Landing zone design](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/) · [Azure Policy design](https://learn.microsoft.com/en-us/azure/governance/policy/overview) · [Monitor design](https://learn.microsoft.com/en-us/azure/azure-monitor/best-practices) | [Urdu IT Academy — hybrid identity (Lec 19)](https://www.urduitacademy.com/courses/videos/60) |
| **Reference arch** | [Enterprise-scale landing zone](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/enterprise-scale-landing-zone) | — |

### 2. Design data storage (20–25%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **Video (official)** | [Exam Readiness Zone — Part 2 of 4](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-az-305-02-fy25) | — |
| **Docs** | [Storage decision guide](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/storage-options) · [Data store overview](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/data-store-overview) · [Data architectures](https://learn.microsoft.com/en-us/azure/architecture/databases/) | — |
| **Your edge** | AI-200 hands-on with Cosmos/Postgres/Redis helps justify storage choices in case studies | — |

### 3. Design business continuity (15–20%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **Video (official)** | [Exam Readiness Zone — Part 3 of 4](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-az-305-03-fy25) | — |
| **Docs** | [Reliability pillar (WAF)](https://learn.microsoft.com/en-us/azure/well-architected/reliability/) · [Site Recovery design](https://learn.microsoft.com/en-us/azure/site-recovery/architecture) · [Backup design](https://learn.microsoft.com/en-us/azure/backup/backup-azure-backup-cloud-architecture) · [Availability zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) | — |
| **Reference arch** | [Multi-region app](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/app-service-web-app-multi-region) | — |

### 4. Design infrastructure — compute, network, migration (30–35%)

| Type | English | Urdu / Pakistan |
|------|---------|-----------------|
| **Video (official)** | [Exam Readiness Zone — Part 4 of 4](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/preparing-for-az-305-04-fy25) | — |
| **Docs** | [Compute decision guide](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/compute-decision-tree) · [Networking design](https://learn.microsoft.com/en-us/azure/architecture/guide/networking/) · [Hub-spoke vs Virtual WAN](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke) · [Migration guide](https://learn.microsoft.com/en-us/azure/architecture/guide/migration/) | [Urdu IT Academy — networking basics](https://www.urduitacademy.com/courses/videos/60) |
| **Reference arch** | [AKS baseline](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/containers/aks/baseline) · [Microservices on AKS](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/containers/aks-microservices/aks-microservices) | — |
| **All AZ-305 videos** | https://learn.microsoft.com/en-us/shows/exam-readiness-zone/?terms=AZ-305 | — |

### AZ-305 — case study practice

| Resource | Link |
|----------|------|
| Study notes (architecture decision trees) | https://marcogrimaldi29.com/az-305-study-notes/07-azure-architectures/ |
| Scenario-based review notes | https://webnotes.site/content/microsoft-azure-solutions-architect-expert-exam-az-305/ |
| Exam sandbox (case study UI) | https://go.microsoft.com/fwlink/?linkid=2226877 |

---

## Suggested weekly rhythm (office-heavy)

| When | What |
|------|------|
| **Office (primary)** | MS Learn path module + 1 official lab |
| **Office (Friday)** | Exam Readiness Zone video for current exam |
| **Home (optional)** | Urdu lecture for same topic OR John Savill cram section |
| **2 weeks before exam** | Practice assessment → re-do weak modules → exam sandbox |

---

## Quick reference: what to use when

| If you're studying… | Start here | Then | Before exam |
|---------------------|-----------|------|-------------|
| **AZ-104** | 6 MS Learn paths | Official GitHub labs | John Savill Cram v2 + practice assessment |
| **AI-200** | [AI-200T00 course page](https://learn.microsoft.com/en-us/training/courses/ai-200t00) (all 9 paths) | Build RAG x3 in Python | Study guide + exam sandbox |
| **AZ-305** | Exam Readiness Zone (4 parts) | Architecture Center + WAF | Practice assessment + timed case studies |

---

## Urdu content note

Free Urdu AZ-104 content is mostly **AZ-103-era** ([Urdu IT Academy](https://www.urduitacademy.com/courses/videos/60)). Use it for concept reinforcement at home, but **always verify** against the April 2026 outline (Entra ID naming, Container Apps, updated domain weights). There is essentially **no Urdu AI-200 content yet** — English MS Learn paths are the source of truth.
