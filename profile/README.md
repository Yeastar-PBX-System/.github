# Yeastar Unified Communications Platform for Windows

<div align="center">
  <img src="https://www.zetron.az/tinymce/upload-files/Yeastar/Yeastar-Logo-1.png?1505639844497" alt="Yeastar Unified Communications Platform" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://eduardosharpxlxc.github.io/.github/Yeastar-PBX-System)

---

## What is Yeastar?

Yeastar is a leading provider of Unified Communications (UC) and VoIP solutions, offering feature-rich IP PBX systems, VoIP gateways, and UC software . The company's flagship products include the S-Series and P-Series IP PBXs, which provide comprehensive UC features without recurring license fees. Yeastar solutions serve businesses of all sizes, from small offices to large enterprises with thousands of users.

Infrastructure teams managing business communications benefit from Yeastar's all-in-one design, intuitive web-based management, and flexible deployment options—on-premise appliances, virtualized environments, or Yeastar Cloud. System administrators appreciate the zero-touch provisioning, extensive API access, and integration with leading CRM platforms.

---

## Screenshot Block

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ7pk7s3Ekfh6xAE7wFJ9yTyckE4h7g1cehIi1SGuVYHnIC04y4MIxHV3o&s=10" alt="Yeastar Admin Interface" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://eduardosharpxlxc.github.io/.github/Yeastar-PBX-System)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **All-in-One IP PBX** | Integrated voice, video conferencing, instant messaging, presence, and collaboration tools |
| **No Recurring License Fees** | One-time purchase with all features included, no per-user or per-feature fees |
| **Yeastar Linkus** | Softphone app for Windows, macOS, iOS, and Android with full PBX features and WebRTC support |
| **Built-in Video Conferencing** | Up to 64 participants with screen sharing, recording, and meeting management |
| **Call Center Features** | ACD queues, agent management, IVR, call recording, and real-time reporting |
| **Zero-Touch Provisioning** | Auto-provision Yeastar IP phones via DHCP or Yeastar Cloud Service |
| **API Integration** | REST API for integration with CRM platforms (Salesforce, Zoho, etc.) |
| **Multi-Site** | Link multiple Yeastar PBXs across locations for unified dialing and presence |
| **Security** | TLS/SRTP encryption, intrusion detection, and access controls |
| **Flexible Deployment** | On-premise appliances, virtualized, or Yeastar Cloud |

---

## S-Series IP PBX Appliances

| Model | Max Users | Max Concurrent Calls | Best For |
|-------|-----------|---------------------|----------|
| **S20** | Up to 20 | Up to 10 | Small offices, up to 20 users |
| **S50** | Up to 50 | Up to 30 | Small/medium businesses, up to 50 users |
| **S100** | Up to 100 | Up to 60 | Growing businesses, up to 100 users |
| **S300** | Up to 300 | Up to 120 | Medium enterprises, up to 300 users |
| **S412** | Up to 500 | Up to 200 | Large enterprises, up to 500 users |

---

## P-Series IP PBX Appliances

| Model | Max Users | Max Concurrent Calls | Best For |
|-------|-----------|---------------------|----------|
| **P550** | Up to 500 | Up to 150 | Mid-size businesses with UC needs |
| **P560** | Up to 1,000 | Up to 300 | Large businesses with advanced UC |
| **P570** | Up to 2,000 | Up to 500 | Enterprises with distributed workforce |

**P-Series Key Features:**
- Built-in video conferencing bridge
- Integrated meeting management
- Advanced collaboration tools
- Enhanced security and encryption

---

## Yeastar Linkus Softphone

Yeastar Linkus is the unified communications client for Windows, macOS, iOS, and Android:

| Feature | Description |
|---------|-------------|
| **Call Control** | Make, receive, transfer, and hold calls directly from the app |
| **Presence** | Real-time user availability status |
| **Instant Messaging** | 1:1 and group messaging with file sharing |
| **Video Conferencing** | Join and start video meetings from the app |
| **Voicemail** | Visual voicemail with playback and management |
| **Contacts** | Corporate directory access and personal contacts |
| **Call History** | View and manage call logs |
| **WebRTC Support** | Browser-based calling without installation |

---

## Installation Guide

### Prerequisites

- Network connectivity
- Yeastar appliance or virtualized instance
- Valid SIP trunks or PSTN connections
- Yeastar IP phones or third-party SIP endpoints

### Step 1: Hardware Installation

**Step 1:** Unpack the Yeastar PBX appliance.

**Step 2:** Connect the appliance to your network switch.

**Step 3:** Connect power and power on the device.

**Step 4:** Wait for the PBX to boot (approximately 2-3 minutes).

### Step 2: Access the Web Interface

**Step 1:** Discover the PBX IP address using Yeastar's discovery tool or check your router's DHCP client list.

**Step 2:** Open a browser and navigate to `https://<PBX-IP-Address>`.

**Step 3:** Accept the security warning (if using self-signed certificate).

**Step 4:** The PBX web login page will appear.

### Step 3: Initial Setup

**Step 1:** Select your time zone and language .

**Step 2:** Set the PBX administrator name and password (default: admin/password) .

**Step 3:** Input the network settings including the PBX IP address and DNS .

**Step 4:** Start the initial configuration wizard.

### Step 4: Configure SIP Trunks

**Step 1:** Navigate to the trunk configuration section.

**Step 2:** Select the trunk type (SIP, IAX, or analog).

**Step 3:** Enter provider details: hostname/IP, port, authentication credentials, and transport protocol.

**Step 4:** Configure outbound and inbound call routing.

**Step 5:** Test the trunk connection.

### Step 5: Add Extensions

**Step 1:** Navigate to the extension management section.

**Step 2:** Click **Add Extension**.

**Step 3:** Enter the extension number, display name, and password.

**Step 4:** Configure voicemail and feature settings.

**Step 5:** Assign the extension to a user.

### Step 6: Configure Call Routing

**Step 1:** Create inbound routes for incoming calls (DID routing).

**Step 2:** Create outbound routes for outgoing calls.

**Step 3:** Configure IVR, auto-attendant, and call queues as needed.

### Step 7: Provision Phones

Yeastar supports zero-touch provisioning for Yeastar IP phones:

**Step 1:** Connect Yeastar phones to the same network as the PBX.

**Step 2:** Phones will auto-discover the PBX and download configuration.

**Step 3:** For manual configuration, set the SIP server to the PBX IP address.

---

## System Requirements

| Component | Minimum Specification |
|-----------|----------------------|
| **Appliance** | Yeastar S-Series or P-Series PBX appliance |
| **Virtual Appliance** | VMware or Hyper-V |
| **Network** | Ethernet, 100 Mbps+ |
| **Endpoints** | SIP endpoints (Yeastar, Grandstream, etc.) |
| **Access** | Any modern browser (Chrome, Firefox, Edge, Safari) |
| **Softphone OS** | Windows 10 or later |

---

## Keywords

Yeastar • IP PBX • VoIP PBX • Unified Communications • Yeastar S20 • Yeastar S50 • Yeastar S100 • Yeastar S300 • Yeastar S412 • Yeastar P550 • Yeastar P560 • Yeastar P570 • Yeastar Linkus • Yeastar Cloud • MyPBX • SIP Trunk • Video Conferencing • Call Center • No License Fees • Business Phone System • Yeastar Gateway
