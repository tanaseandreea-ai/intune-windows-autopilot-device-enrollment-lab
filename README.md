# Microsoft Intune & Windows Autopilot Lab: Device Enrollment, Compliance Policies, BitLocker & App Deployment

## 1. Executive Summary & Business Scenario
Manual device imaging and local administrator provisioning slow down employee onboarding and introduce security gaps. This project demonstrates an end-to-end **Zero-Touch Deployment** architecture for **VeloTech** using **Microsoft Intune** and **Windows Autopilot** (aligned with **MD-102**), automating device enrollment, standard-user privilege enforcement, silent BitLocker disk encryption, compliance verification, and application delivery.

---

## 2. Zero-Touch Onboarding Architecture

```mermaid
flowchart LR
    A["1. Hardware Hash Imported<br/>(Get-WindowsAutopilotInfo)"] --> B["2. Dynamic Device Group<br/>(DG-VT-Autopilot-Corporate-Devices)"]
    B --> C["3. Autopilot User-Driven Profile<br/>(Standard User + VT-LAP-%SERIAL%)"]
    C --> D["4. OOBE & Enrollment Status Page<br/>(App & Policy Enforcement)"]
    D --> E["5. Silent BitLocker Encryption<br/>(Recovery Key Escrowed to Entra ID)"]
    E --> F["6. Intune Compliance Verified<br/>(Compliant Corporate Posture)"]
```

---

## 3. Implementation & Verification

### Phase 1: Dynamic Device Grouping & Autopilot Deployment Profile
* Enabled **Automatic MDM Enrollment** in Microsoft Intune.
* Provisioned dynamic security group **`DG-VT-Autopilot-Corporate-Devices`** using query rule `(device.devicePhysicalIDs -any (_ -contains "[ZTDId]"))` to automatically target all corporate Autopilot devices.
* Configured User-Driven deployment profile **`AP-WIN11-UserDriven-Corporate`**:
  * Joined to **Microsoft Entra ID** with **Standard User** account privileges (preventing local admin exposure).
  * Applied automated hostname template **`VT-LAP-%SERIAL%`** and enabled the **Enrollment Status Page (ESP)**.

![Dynamic Device Group](screenshots/01-intune-dynamic-device-group.png)
![Autopilot Deployment Profile](screenshots/02-autopilot-deployment-profile.png)

### Phase 2: Compliance Baseline & Silent BitLocker Encryption
* Configured Compliance Policy **`COMP-WIN11-Corporate-Baseline`** enforcing **Secure Boot**, **Windows Firewall**, and **Microsoft Defender Antivirus**. *(Note: During QEMU/UTM virtualized testing without physical discrete TPM hardware, BitLocker storage encryption returned error `2016281112 Remediation failed` and was scoped out of the virtualized lab baseline after validation).*
* Deployed Endpoint Security Disk Encryption profile **`SEC-WIN11-Silent-BitLocker-Encryption`** configured for silent XTS-AES 256-bit encryption and automatic recovery key escrow to Microsoft Entra ID.

![Compliance Policy](screenshots/03-intune-compliance-policy.png)
![BitLocker Encryption Profile](screenshots/04-intune-bitlocker-profile.png)

### Phase 3: Application Delivery & Live OOBE Enrollment Validation
* Assigned **Company Portal** (`Microsoft Store app (new)`) as a **Required** application for self-service software access.
* Captured the device Hardware Hash (`Get-WindowsAutopilotInfo.ps1`) on a clean Windows 11 Pro machine, imported it into Intune, and completed the **Zero-Touch OOBE onboarding** flow.
* Verified automated device renaming (`VT-LAP-`) and **Compliant** device posture in Microsoft Intune Admin Center.

![Company Portal App](screenshots/05-intune-company-portal-app.png)
![Device Compliant Status](screenshots/06-device-compliant-status.png)
