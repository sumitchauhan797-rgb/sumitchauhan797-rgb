<div align="center">

<!-- Animated Waving Gradient Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A1120,50:0F294A,100:00D2FF&height=220&section=header&text=Sumit%20Chauhan&fontSize=52&fontColor=FFFFFF&fontAlignY=38&desc=Cloud%20%26%20DevOps%20Engineer%20%7C%20Azure%20Landing%20Zone%20Architect&descSize=18&descAlignY=60&font=Outfit&animation=twinkling" width="100%" />

<!-- Dual Animated Typing SVGs -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=600&size=22&pause=1000&color=00D2FF&center=true&vCenter=true&width=850&lines=Cloud+%26+DevOps+Engineer+%7C+Azure+Landing+Zone+Architect;Enterprise+Governance+%E2%80%A2+Hub-and-Spoke+Networking+%E2%80%A2+Zero+Trust" alt="Typing SVG Line 1" />
</a>
<br/>
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&pause=1200&color=A78BFA&center=true&vCenter=true&width=850&lines=Tenant+Root+MG+%E2%80%A2+Platform+MG+%E2%80%A2+Landing+Zone+MG+%E2%80%A2+Entra+ID;Azure+Firewall+%E2%80%A2+VPN+GW+%E2%80%A2+Bastion+%E2%80%A2+Log+Analytics+%E2%80%A2+Spoke+VNets" alt="Typing SVG Line 2" />
</a>

<br/><br/>

<!-- Executive Impact Metric Badges -->
![Azure Landing Zone](https://img.shields.io/badge/Architecture-Azure%20Landing%20Zone-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Zero Trust](https://img.shields.io/badge/Security-Entra%20ID%20Zero%20Trust-A78BFA?style=for-the-badge&logo=microsoft&logoColor=white)
![Networking](https://img.shields.io/badge/Network-Hub%20%26%20Spoke%20VNet-00D2FF?style=for-the-badge&logo=cloudflare&logoColor=white)
![Observability](https://img.shields.io/badge/Monitoring-Azure%20Monitor%20%26%20LAW-10B981?style=for-the-badge&logo=datadog&logoColor=white)

<br/>

<!-- Contact & Profile Views -->
[![Email](https://img.shields.io/badge/Email-sumitchauhan797%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:sumitchauhan797@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sumit%20Chauhan-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sumit-chauhan-b69921435)
![Profile Views](https://komarev.com/ghpvc/?username=sumitchauhan797-rgb&color=00D2FF&style=flat-square&label=PROFILE+VIEWS)

<br/>

<!-- Quick Navigation Bar -->
[Governance & Hierarchy](#1-enterprise-governance--management-group-hierarchy) •
[Hub & Spoke Networking](#2-hub-and-spoke-networking--perimeter-security) •
[Identity & Observability](#3-identity-zero-trust--centralized-observability) •
[Workload Lifecycle](#4-workload-lifecycle--environment-promotion) •
[Toolchain](#5-enterprise-toolchain--tech-stack) •
[GitHub Stats](#6-live-github-analytics)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:0A1120&height=2" width="100%" />

## Executive Summary & Architectural Pillars

Designing and automating **enterprise-grade Azure Landing Zones** with strict separation of duties across **Platform Shared Services** (`Identity`, `Connectivity`, `Management`) and **Workload Layers** (`Dev`, `Test`, `UAT`), backed by **Entra ID Zero Trust**, **Hub-and-Spoke perimeter security**, and **centralized observability**.

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🏛️ 1. Management Group Governance</h3>
      <ul>
        <li><b>Tenant Root Group</b> hierarchy enforcing policy inheritance.</li>
        <li><b>Platform MG</b> isolating Identity, Connectivity, and Management.</li>
        <li><b>Landing Zone MG</b> hosting Dev, Test, and UAT subscriptions.</li>
        <li><b>Sandbox & Decommissioned</b> MGs for POCs and lifecycle retirement.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🌐 2. Hub-and-Spoke Networking</h3>
      <ul>
        <li>Centralized <b>Hub VNet</b> under Connectivity MG.</li>
        <li>Perimeter defense with <b>Azure Firewall</b> & <b>VPN Gateway</b>.</li>
        <li>Zero-public-IP VM access via <b>Azure Bastion</b>.</li>
        <li>Isolated <b>Spoke VNets</b> per environment (Dev, Test, UAT).</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔐 3. Identity & Zero Trust Foundation</h3>
      <ul>
        <li><b>Identity MG</b> anchored by <b>Microsoft Entra ID</b>.</li>
        <li>Centralized <b>Authentication & Authorization</b> (RBAC / PIM).</li>
        <li>Zero Trust network segmentation between Hub and Spokes.</li>
        <li>Least-privilege subscription and resource group boundaries.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>📊 4. Centralized Observability & Lifecycle</h3>
      <ul>
        <li><b>Management MG</b> hosting <b>Azure Monitor</b>.</li>
        <li>Centralized <b>Log Analytics Workspaces</b> for telemetry & audit.</li>
        <li>Controlled promotion from <b>Sandbox POC</b> to <b>Dev / Test / UAT</b>.</li>
        <li>Structured retirement path via <b>Decommissioned MG</b>.</li>
      </ul>
    </td>
  </tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:A78BFA,100:0A1120&height=2" width="100%" />

## 1. Enterprise Governance & Management Group Hierarchy

The Azure Landing Zone is structured under the **Tenant Root Group** into four primary Management Groups to enforce RBAC, Azure Policy, and blast-radius isolation:

```mermaid
graph TD
    TRG[Tenant Root Group] --> SBX[Sandbox MG]
    TRG --> PLT[Platform MG - Shared Services]
    TRG --> LZM[Landing Zone MG - Workload Layer]
    TRG --> DEC[Decommissioned MG]

    SBX --> SBX_SUB[Sandbox Subscription]
    SBX_SUB --> POC_RG[POC Resource Group - VMs]

    PLT --> ID_MG[Identity MG]
    PLT --> CON_MG[Connectivity MG]
    PLT --> MGT_MG[Management MG]

    ID_MG --> ENTRA[Entra ID - AuthN / AuthZ / Zero Trust]
    CON_MG --> CON_RG[Connectivity RG: Hub VNet, VPN GW, Firewall, Bastion]
    MGT_MG --> MGT_RG[Management RG: Azure Monitor, Log Analytics Workspaces]

    LZM --> NONPROD_SUB[Non-Prod Subscription]
    LZM --> PROD_SUB[Prod Subscription]

    NONPROD_SUB --> DEV_RG[Dev RG: Spoke VNet, VMs, LB/AppGW]
    NONPROD_SUB --> TEST_RG[Test RG: Spoke VNet, VMs, LB/AppGW]
    NONPROD_SUB --> UAT_RG[UAT RG: Spoke VNet, VMs, LB/AppGW]
    PROD_SUB --> PROD_RG[Prod RG: Spoke VNet, VMs, LB/AppGW]

    DEC --> DEC_UAT[Decommissioned UAT Subscription]
```

| Management Group | Purpose | Key Subscriptions / Services | Governance Boundary |
| :--- | :--- | :--- | :--- |
| **Platform MG** | Shared foundational services | Identity, Connectivity, Management | Strict central platform team RBAC |
| **Landing Zone MG** | Application & workload hosting | `Non-Prod` (`Dev`, `Test`, `UAT`) & `Prod` Subscriptions | Environment-scoped RBAC & Policy |
| **Sandbox MG** | Experimentation & POCs | `Sandbox` Subscription (`POC` RG) | Isolated from corporate Hub VNet |
| **Decommissioned MG** | Retired workloads & audit hold | Decommissioned `UAT` Subscription | Read-only / pending deletion |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:0A1120&height=2" width="100%" />

## 2. Hub-and-Spoke Networking & Perimeter Security

All workload environments (`Dev`, `Test`, `UAT`) connect through a centralized **Hub VNet** managed under **Connectivity MG**, ensuring unified egress filtering, hybrid connectivity, and secure administrative access.

```mermaid
flowchart LR
    ONPREM[On-Premises / Branch] --> VPNGW[VPN Gateway]
    subgraph HUB[Connectivity MG - Hub VNet]
        VPNGW --> AZFW[Azure Firewall]
        BASTION[Azure Bastion]
    end
    AZFW --> DEV_SPK[Dev Spoke VNet - VMs & LB]
    AZFW --> TEST_SPK[Test Spoke VNet - VMs & LB]
    AZFW --> UAT_SPK[UAT Spoke VNet - VMs & LB]
    AZFW --> PROD_SPK[Prod Spoke VNet - VMs & LB]
    BASTION -.-> DEV_SPK
    BASTION -.-> TEST_SPK
    BASTION -.-> UAT_SPK
    BASTION -.-> PROD_SPK
```

- **Hub VNet:** Central transit network hosting **VPN Gateway**, **Azure Firewall**, and **Azure Bastion**.
- **Spoke VNets:** Dedicated virtual networks per workload environment (`Dev`, `Test`, `UAT`) hosting Virtual Machines and Load Balancing / Application Gateway components.
- **Zero Public IPs on VMs:** Administrative RDP/SSH is brokered exclusively through **Azure Bastion**.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:A78BFA,100:0A1120&height=2" width="100%" />

## 3. Identity, Zero Trust & Centralized Observability

| Domain | Management Group | Core Services | Architectural Standard |
| :--- | :--- | :--- | :--- |
| **Identity & Access** | `Identity MG` | **Microsoft Entra ID** | Centralized Authentication, Authorization, and Zero Trust foundation |
| **Monitoring & Logging** | `Management MG` | **Azure Monitor**, **Log Analytics Workspaces** | Unified diagnostic logs, VM insights, firewall logs, and alerting |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:0A1120&height=2" width="100%" />

## 4. Workload Lifecycle & Environment Promotion

Workloads follow a structured promotion and retirement lifecycle across Management Groups:
1. **POC (`Sandbox MG`):** Rapid prototyping in isolated Sandbox subscription.
2. **Dev (`Landing Zone MG - Non-Prod`):** Initial integration with Spoke VNet and shared platform services.
3. **Test (`Landing Zone MG - Non-Prod`):** Validation, security scanning, and performance testing.
4. **UAT (`Landing Zone MG - Non-Prod`):** Pre-production user acceptance testing.
5. **Prod (`Landing Zone MG - Prod`):** Production workload deployment with strict change-control, HA, and SLA enforcement.
6. **Retirement (`Decommissioned MG`):** Controlled subscription offboarding and resource cleanup.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:A78BFA,100:0A1120&height=2" width="100%" />

## 5. Enterprise Toolchain & Tech Stack

| Category | Technologies & Tools |
| :--- | :--- |
| **Cloud & Identity** | ![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Entra ID](https://img.shields.io/badge/Entra_ID-0078D4?style=flat-square&logo=microsoft&logoColor=white) |
| **IaC & Automation** | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **CI/CD & DevSecOps** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white) |
| **Networking & Security** | ![Azure Firewall](https://img.shields.io/badge/Azure_Firewall-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure Bastion](https://img.shields.io/badge/Azure_Bastion-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) |
| **Observability** | ![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Log Analytics](https://img.shields.io/badge/Log_Analytics-10B981?style=flat-square&logo=microsoftazure&logoColor=white) |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:0A1120&height=2" width="100%" />

## 6. Live GitHub Analytics

<div align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=sumitchauhan797-rgb&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=6" alt="GitHub Trophies" />
  <br/><br/>
  <img src="https://github-readme-stats.vercel.app/api?username=sumitchauhan797-rgb&show_icons=true&theme=tokyonight&bg_color=0A1120&hide_border=true&title_color=00D2FF&icon_color=A78BFA" alt="GitHub Stats" height="170" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sumitchauhan797-rgb&layout=compact&theme=tokyonight&bg_color=0A1120&hide_border=true&title_color=00D2FF" alt="Top Languages" height="170" />
  <br/><br/>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=sumitchauhan797-rgb&theme=tokyonight&background=0A1120&hide_border=true&ring=00D2FF&fire=A78BFA&currStreakLabel=00D2FF" alt="GitHub Streak" />
  <br/><br/>
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=sumitchauhan797-rgb&theme=tokyo-night&bg_color=0A1120&color=00D2FF&line=A78BFA&point=FFFFFF&area=true&hide_border=true" width="100%" alt="Activity Graph" />
</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D2FF,50:0F294A,100:0A1120&height=120&section=footer" width="100%" />
