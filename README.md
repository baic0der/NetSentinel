# NetSentinel

## Network Security Monitoring & SIEM-Inspired Platform

NetSentinel is a personal cybersecurity and network monitoring project designed to explore practical concepts in **network security monitoring, security event processing, detection, risk assessment, device visibility, and AI-assisted analysis**.

It provides a centralized desktop security console for monitoring network devices, reviewing security events, evaluating threat posture, and assisting investigation through an integrated AI assistant.

> **Project Status:** Active personal/portfolio project under development.
> NetSentinel is a learning and demonstration project and is **not intended to be presented as a production enterprise SIEM**.

---

## 📸 Security Console

![NetSentinel Dashboard](screenshots/dashboard.png)

The Command Center provides an overview of the current monitored environment, including device visibility, security events, threat posture, network activity, runtime status, and AI integration.

---

# What NetSentinel Does

NetSentinel follows a security-monitoring workflow:

```text
Discover
   ↓
Observe
   ↓
Detect
   ↓
Assess
   ↓
Investigate
   ↓
Assist
```

### 🔎 Discover

Network discovery identifies devices present on the monitored network and maintains an inventory of their current state.

### 👁️ Observe

Network and system observations are collected and converted into events that can be processed by the application.

### 🛡️ Detect

Detection logic evaluates network activity for potentially suspicious conditions, including ARP-related conflicts and changes.

### 📊 Assess

Events are evaluated using decision and risk-processing logic to provide additional context about their severity and current state.

### 🔬 Investigate

Operators can inspect individual devices and security events, including available identity information, evidence, timestamps, risk, decisions, and associated device information.

### 🤖 Assist

An integrated AI assistant can summarize runtime information, explain alerts, and generate reports using available NetSentinel telemetry.

---

# Key Capabilities

## Network Device Discovery

NetSentinel maintains a live inventory of discovered network devices.

Device information can include:

* IP address
* MAC address
* Hostname
* Device type
* Vendor
* Trust state
* Enforcement state
* Last-seen information
* Risk information
* Detection evidence

### Device Inventory

![NetSentinel Device Inventory](screenshots/device-inventory.png)

---

## Security Events

The Security Events interface provides an event stream for reviewing network discovery activity and security-related observations.

Events can contain contextual information such as:

* Timestamp
* Event type
* Source information
* IP address
* MAC address
* Decision
* Risk/severity
* Confidence
* Investigation state
* Detection evidence
* Associated device
* Event description

### Security Events

![NetSentinel Security Events](screenshots/security-events.png)

---

## ARP Security Detection

One of NetSentinel's primary cybersecurity components is its ARP-related detection capability.

The detection pipeline is designed to identify suspicious conditions such as:

* Unexpected IP-to-MAC changes
* Gateway MAC changes
* Duplicate IP conditions
* Suspicious ARP activity
* Invalid or malformed ARP information
* Changes that conflict with previously observed network state

Detection results are processed as security events and can subsequently contribute to risk assessment and threat posture.

---

## Threat Posture

The Threats interface provides a high-level interpretation of the current security state derived from the application's event and risk-processing pipeline.

It provides information such as:

* Current threat posture
* Overall risk level
* Risk score
* Security event count
* Detected attack signals
* Runtime security state
* Detected ARP-related security events
* Current monitored device count

### Threat Posture

![NetSentinel Threat Posture](screenshots/threats.png)

The Threat Posture view is intended as a high-level operational summary. Detailed investigation remains available through the Security Events and Device Inventory interfaces.

---

# AI-Assisted Security Analysis

NetSentinel includes an AI assistant that provides a conversational analysis layer over available application telemetry.

### AI Assistant

![NetSentinel AI Assistant](screenshots/ai-assistant.png)

The assistant can support tasks such as:

* Explaining recent alerts
* Summarizing recent events
* Generating security reports
* Answering questions about the current runtime state
* Assisting with investigation and interpretation

For example, a generated report can reference information such as:

* Number of monitored devices
* Online devices
* Trusted and unknown devices
* Recorded events
* Active alert signals
* Enforcement state
* Monitoring status

The AI layer is designed as an **assistance mechanism**, not the source of truth for security decisions.

The underlying detection, event, and risk-processing logic remains responsible for producing the security state that the AI can summarize or explain.

---

# Architecture

NetSentinel uses an event-driven architecture that separates collection, event processing, decision-making, analytics, runtime state, and presentation.

```text
                Network / System Sources
                         │
                         ▼
                    Collectors
                         │
                         ▼
                    Dispatcher
                         │
                         ▼
                  Event Processing
                         │
             ┌───────────┼───────────┐
             ▼           ▼           ▼
        Decision       Risk       Analytics
         Engine       Engine       Engine
             │           │           │
             └───────────┼───────────┘
                         ▼
                   Runtime State
                         │
                         ▼
                   Security Console
                         │
                         ▼
                AI-Assisted Analysis
```

The separation between these components allows detection and processing logic to remain independent from the graphical interface.

---

##Technology Stack

#Core Application
Python 3.13	      
PySide6 / Qt 6	
QML / Qt Quick	  
#Network Security
Scapy	   
Nmap	

#AI / LLM
Python                              
C++	   
CMake	   
llama.cpp	      
OpenRouter	   
OpenAI	         
OpenAI-compatible APIs

#Persistence
JSON	                                                     
Log files	          

#Development Environment
Git / GitHub	        
Linux / Ubuntu	  
CMake	                

---

# Security Monitoring Workflow

A simplified event-processing workflow is:

```text
Network Observation
        │
        ▼
Event Collection
        │
        ▼
Event Dispatch
        │
        ▼
Detection / Decision Logic
        │
        ▼
Risk Assessment
        │
        ▼
Runtime State
        │
        ├──────────────► Security Events
        │
        ├──────────────► Threat Posture
        │
        ├──────────────► Device Inventory
        │
        └──────────────► AI-Assisted Analysis
```

This architecture was developed to better understand how individual network observations can become security-relevant events and how those events can be presented for investigation.

---

# Project Goals

The project is intended to provide hands-on experience with:

* Network security monitoring
* SIEM concepts
* Security event processing
* Network device discovery
* ARP security detection
* Risk assessment
* Event correlation and analysis
* Security alert investigation
* Python application development
* Desktop GUI development
* AI API integration
* Linux networking
* Troubleshooting and system design

---

# Current Development Status

NetSentinel is an ongoing personal project.

Current development areas include:

* Improving detection reliability
* Expanding network security monitoring
* Improving event processing and validation
* Refining risk assessment
* Improving security analytics
* Strengthening device state management
* Improving the PySide6 interface
* Expanding response and enforcement capabilities
* Improving AI-assisted analysis
* Increasing automated testing and validation

The project is continuously being refined as part of my practical learning in networking, cybersecurity, software engineering, and AI-assisted development.

---

# Limitations

NetSentinel should currently be considered a **personal learning and portfolio project**.

It does not attempt to replace mature enterprise security platforms such as commercial SIEM, IDS/IPS, EDR, or SOAR products.

Detection results should be validated against underlying network evidence, and AI-generated explanations should not be treated as authoritative security decisions.

---

# What I Learned

Building NetSentinel has given me practical experience connecting several areas of IT and cybersecurity:

* Network communication
* Packet-level analysis
* Device discovery
* Security detection
* Event-driven software architecture
* Risk evaluation
* GUI application development
* API integration
* AI-assisted analysis
* Debugging and troubleshooting

The project has also helped me understand that security monitoring is not simply about detecting an event. A useful security system needs to provide enough context for an operator to understand **what happened, which device was involved, how significant it is, and what should be investigated next**.

---

# Screenshots

### Dashboard

<img width="1280" height="720" alt="NetSentinel-Dashboard" src="https://github.com/user-attachments/assets/4c8373cb-051a-4d95-8bf2-6675bd13c53c" />

### Device Inventory

<img width="1280" height="720" alt="NetSentinel-Devices" src="https://github.com/user-attachments/assets/b893ad1c-d912-4b02-984c-5e7146d5f596" />

### Security Events

<img width="1280" height="720" alt="NetSentinel-Events" src="https://github.com/user-attachments/assets/4db75041-c383-42e7-a5b7-c4c36cdec822" />


### Threat Posture

<img width="1280" height="720" alt="NetSentinel-Threats" src="https://github.com/user-attachments/assets/cc133ec9-5a9c-4904-a30f-9aeeba686649" />


### AI Assistant

<img width="1280" height="720" alt="NetSentinel-Ai" src="https://github.com/user-attachments/assets/cc30e28b-36e3-4680-a97a-ea51808a3f99" />


# Project Status

**Active Development**

NetSentinel is being developed as a personal cybersecurity portfolio project while continuing to expand my practical knowledge of networking, security monitoring, Python development, and AI-assisted tools.
