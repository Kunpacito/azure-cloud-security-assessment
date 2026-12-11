# Azure Cloud Security Assessment

A hands-on lab where I built a small Azure environment, deliberately introduced common cloud misconfigurations, detected them with **Prowler**, remediated them, and re-scanned to verify the improvement.

> **Note:** This is a personal/academic lab using an Azure for Students subscription and dummy data only. It is not a production system.

## Overview

Most cloud data leaks come from misconfiguration rather than sophisticated attacks. This project follows a full cycle:

**Build → Misconfigure → Detect (Prowler) → Remediate → Re-scan**

## Environment

| Component | Purpose |
|---|---|
| Resource Group `rg-hardening-lab` | Holds all lab resources (deleted after the lab) |
| Storage Account + container `data` | Target of the public blob exposure test (dummy `test.txt`) |
| Ubuntu VM + NSG | Target of the open SSH rule |

**Tools:** Azure Portal, Azure Cloud Shell, Prowler v5.54.0

## Deliberate Misconfigurations (Before)

1. **Anonymous Blob access:** enabled storage-level anonymous access and set the container to *Blob*. Confirmed the dummy file was readable from a private (Incognito) browser session.
2. **SSH open to any source:** NSG inbound rule for port 22 with source *Any*.
3. **Standing Owner role:** permanent subscription-level Owner assignment (reviewed, not changed; see Limitations).
4. **MFA:** reviewed; already enabled (control passed).

## Results

| Metric | Before | After |
|---|---|---|
| Failed checks | 12 | [10] |
| Passed checks | 6 | [8] |

### Key findings and remediation

| Finding | Severity | Before | Remediation | After |
|---|---|---|---|---|
| Anonymous blob access enabled | High | FAIL | Container set to Private; storage-level anonymous access disabled | PASS |
| Default network rule is Allow | High | FAIL | Network access restricted to selected networks | PASS |
| Secure transfer / TLS | High/Medium | [state] | HTTPS-only enforced; minimum TLS 1.2 | PASS |
| SSH open to any source | High | Open | NSG source restricted to a single trusted IP | Restricted |
| Standing subscription Owner | n/a | Permanent | Documented; demonstrated a scoped Storage Blob Data Reader role at resource group level | Finding + recommendation |

### Evidence

| Before | After |
|---|---|
| ![Container Blob](https://github.com/Kunpacito/azure-cloud-security-assessment/blob/main/before/before-01-container-blob.png) | ![Container Private](screenshots/after/after-01-container-private.png) |
| ![Prowler Before](screenshots/before/before-06-prowler-summary.png) | ![Prowler After](screenshots/after/after-06-prowler-summary.png) |

*(Add remaining screenshots in the same format.)*

## Accepted Risks (intentionally not remediated)

| Check | Reason |
|---|---|
| Customer-managed keys (High) | Requires Key Vault; cost and key-management overhead exceed lab needs. Data is still encrypted with Microsoft-managed keys. |
| Geo-redundant storage (Medium) | Higher cost; no cross-region DR requirement in a lab. |
| Private endpoints (Medium) | Requires VNet and extra cost. |
| Infrastructure encryption (Low) | Can only be enabled at account creation. |
| SMB channel encryption (Medium) | File shares are not used. |

## Challenges

**VM and Storage creation failed ("Size not available" / policy deny).** After ruling out quota and resource-provider issues, I read the Azure **Activity Log** JSON and found the *Allowed resource deployment regions* policy (`sys.regionrestriction`) assigned by the university tenant. Switching to an allowed region (Japan East) fixed it.

**Lesson:** read source logs before guessing, and understand how governance policies work in real organizations.

## Limitations

- Small lab (one storage account, one VM); not representative of enterprise scale.
- Prowler was run against the **storage** service only, not the whole subscription.
- I did not remove my own Owner role to avoid locking myself out; it is documented as a finding with recommendations (least privilege, PIM / just-in-time access).
- Infrastructure as Code (Terraform) is not yet implemented.

## What I Learned

- Misconfiguration is a primary cloud risk (defense in depth: account level, container level, network, identity).
- Least privilege and the risks of standing admin access.
- Reading scanner output, triaging findings, and justifying accepted risks.
- Verifying fixes with before/after evidence.

## Next Steps

- [ ] Terraform baseline for the hardened configuration
- [ ] Enable Microsoft Defender for Cloud and review Secure Score
- [ ] Re-scan the full subscription with Prowler
