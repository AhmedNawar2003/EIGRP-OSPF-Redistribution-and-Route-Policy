# 🌐 Advanced EIGRP & OSPF Redistribution with Route-Map Policies

<div align="center">

![Cisco](https://img.shields.io/badge/Cisco-IOS-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![EIGRP](https://img.shields.io/badge/EIGRP-AS%201-0078D4?style=for-the-badge)
![OSPF](https://img.shields.io/badge/OSPF-Multi--Area-orange?style=for-the-badge)
![GNS3](https://img.shields.io/badge/GNS3-Network%20Simulation-0078D4?style=for-the-badge)
![Routing](https://img.shields.io/badge/Advanced-Routing-success?style=for-the-badge)

**Advanced Routing Integration | Selective Redistribution | Route Filtering | Network Services**

<img src="Redistribution and EIGRP.png"
     alt="EIGRP and OSPF Network Topology"
     width="100%"/>

</div>

---

## 📌 Project Overview

This project demonstrates the integration of two dynamic routing protocols, **EIGRP and Multi-Area OSPF**, within a simulated enterprise network using GNS3.

The network uses a central router (R1) as the redistribution point between two independent routing domains, while also providing external connectivity through an ISP.

The main objective is to implement controlled bidirectional route redistribution using route-map policies, allowing specific networks to be advertised between routing protocols with different metrics and OSPF external route types.

The project also covers manual EIGRP route summarization, EIGRP Stub configuration, default route propagation, NAT overload, routing authentication, and network troubleshooting.

## 🏗️ Network Topology

![EIGRP and OSPF Network Topology](Topology/EIGRP-OSPF-Topology.png)

### Network Architecture

The topology consists of three main components:

### 1. EIGRP Autonomous System 1

- R1 acts as the central EIGRP router and redistribution point.
- R6 and R7 participate in EIGRP AS 1.
- SW2 provides Layer 2 connectivity between R6 and R7.
- R1 connects to R6 and R7 through separate serial interfaces.
- Multiple loopback interfaces on R1 represent the 172.31.x.x networks.

**EIGRP Connections:**

| R1 Interface | Connected Device | Network |
|---|---|---|
| Serial1/0 | R7 | 10.1.24.0/24 |
| Serial1/2 | R6 | 10.1.34.0/24 |

### 2. Multi-Area OSPF Autonomous System

The OSPF domain consists of three areas:

| Area | Routers | Description |
|---|---|---|
| Area 0 | R1, R2, R3 | Backbone Area |
| Area 20 | R2, R4 | Non-Backbone Area |
| Area 30 | R3, R5 | Non-Backbone Area |

**OSPF Connections:**

- R1 connects to the OSPF backbone through FastEthernet0/0.
- SW1 provides connectivity between R1, R2, and R3.
- R2 connects to R4 through the 10.1.20.0/24 network.
- R3 connects to R5 through the 10.1.30.0/24 network.

### 3. ISP Connectivity

- R1 connects to the ISP through Serial1/1.
- The WAN network is 192.168.1.0/24.
- R1 uses the ISP next-hop address 192.168.1.2.
- R1 provides default route propagation and NAT services for internal networks.

---

## 🎯 Project Objectives

| # | Objective | Implementation |
|---|---|---|
| 01 | EIGRP Configuration | Configure EIGRP AS 1 |
| 02 | Manual Summarization | Summarize 172.31.x.x networks |
| 03 | Default Route | Create and propagate the ISP default route |
| 04 | NAT Overload | Enable PAT for selected internal networks |
| 05 | EIGRP Stub | Configure R1 as an EIGRP Stub router |
| 06 | EIGRP → OSPF | Selective redistribution using route-map |
| 07 | OSPF → EIGRP | Selective redistribution using route-map |
| 08 | Routing Authentication | Configure EIGRP MD5 authentication |
| 09 | OSPF Authentication | Configure OSPF authentication |

---

# ⚙️ Implementation Details

## 1. EIGRP AS 1 Configuration

Configure EIGRP Autonomous System 1 on R1, R6, and R7.

**Key Implementations:**

- EIGRP AS 1 configuration.
- Network advertisement.
- EIGRP neighbor establishment.
- MD5 authentication using key chains.
- Redistribution of static and OSPF routes into EIGRP.

### EIGRP Authentication

A key chain named `Ahmed_Key` is configured on R1.

```cisco
key chain Ahmed_Key
 key 1
  key-string CCNA
 key 2
  key-string CCNP
```

Apply authentication on the EIGRP interfaces:

```cisco
interface Serial1/0
 ip authentication mode eigrp 1 md5
 ip authentication key-chain eigrp 1 Ahmed_Key

interface Serial1/2
 ip authentication mode eigrp 1 md5
 ip authentication key-chain eigrp 1 Ahmed_Key
```

---

## 2. Manual EIGRP Route Summarization

Configure manual route summarization on R1 to reduce the number of advertised EIGRP routes.

The six loopback networks are:

| Loopback | Network |
|---|---|
| Loopback0 | 172.31.0.0/24 |
| Loopback1 | 172.31.1.0/24 |
| Loopback2 | 172.31.2.0/24 |
| Loopback3 | 172.31.3.0/24 |
| Loopback4 | 172.31.4.0/24 |
| Loopback5 | 172.31.5.0/24 |

### Accurate Summary Design

Instead of advertising one broad summary that includes unused networks, two summaries are used:

| Summary Address | Prefix | Covered Networks |
|---|---|---|
| 172.31.0.0 | /22 | 172.31.0.0 – 172.31.3.0 |
| 172.31.4.0 | /23 | 172.31.4.0 – 172.31.5.0 |

### Configuration

Apply the summaries on both EIGRP-facing interfaces:

```cisco
interface Serial1/0
 ip summary-address eigrp 1 172.31.0.0 255.255.252.0 5
 ip summary-address eigrp 1 172.31.4.0 255.255.254.0 5

interface Serial1/2
 ip summary-address eigrp 1 172.31.0.0 255.255.252.0 5
 ip summary-address eigrp 1 172.31.4.0 255.255.254.0 5
```

**Benefits:**

- Reduces routing table entries.
- Minimizes unnecessary routing updates.
- Improves routing scalability.
- Provides accurate summarization boundaries.

---

## 3. Default Route Creation & Propagation

R1 acts as the gateway toward the ISP and distributes default route information into both routing domains.

### Static Default Route

```cisco
ip route 0.0.0.0 0.0.0.0 192.168.1.2
```

### Default Route into EIGRP

```cisco
router eigrp 1
 redistribute static metric 100000 100 1 1 1500
```

### Default Route into OSPF

```cisco
router ospf 1
 default-information originate
```

**Expected Result:**

- EIGRP routers learn the default route through EIGRP redistribution.
- OSPF routers learn the default route through OSPF default information origination.
- Internal networks can use R1 as their external gateway.

---

## 4. NAT Overload (PAT) Configuration

Configure NAT Overload on R1 to provide external connectivity for selected internal networks.

### Networks Allowed for NAT

| Routing Domain | Network |
|---|---|
| EIGRP | 10.1.25.0/24 |
| EIGRP | 10.1.2.0/24 |
| OSPF | 20.0.0.0/8 |
| OSPF | 30.0.0.0/8 |

### NAT Interface Roles

| Interface | NAT Role |
|---|---|
| FastEthernet0/0 | Inside |
| Serial1/0 | Inside |
| Serial1/2 | Inside |
| Serial1/1 | Outside |

### Configuration

```cisco
access-list 1 permit 10.1.25.0 0.0.0.255
access-list 1 permit 10.1.2.0 0.0.0.255
access-list 1 permit 20.0.0.0 0.255.255.255
access-list 1 permit 30.0.0.0 0.255.255.255

ip nat inside source list 1 interface Serial1/1 overload
```

**Key Features:**

- Dynamic NAT Overload.
- Port Address Translation (PAT).
- Multiple internal source networks.
- Shared external interface address.

---

## 5. EIGRP Stub Configuration

Configure R1 as an EIGRP Stub router using the following options:

```cisco
router eigrp 1
 eigrp stub connected summary static redistributed
```

### Enabled Route Types

| Option | Purpose |
|---|---|
| Connected | Advertise connected routes |
| Summary | Advertise summary routes |
| Static | Advertise redistributed static routes |
| Redistributed | Advertise redistributed routes |

**Benefits:**

- Reduces unnecessary EIGRP query propagation.
- Improves EIGRP scalability.
- Controls the types of routes advertised by the stub router.

---

# 🔄 6. EIGRP-to-OSPF Route Redistribution

One of the main objectives of this project is to implement selective redistribution from EIGRP AS 1 into OSPF using route-map policies.

Instead of redistributing all routes with identical metrics, different networks are handled according to specific policies.

### Redistribution Policy

| Source Network | OSPF External Type | Metric | Action |
|---|---|---|---|
| 172.31.0.0/24 | E2 | 50 | Permit |
| 172.31.1.0/24 | E2 | 50 | Permit |
| 172.31.2.0/24 | E1 | 70 | Permit |
| 172.31.3.0/24 | E1 | 70 | Permit |
| 172.31.4.0/24 | — | — | Deny |
| 172.31.5.0/24 | — | — | Deny |
| Other EIGRP Networks | E2 | 20 | Permit |

### Step 1: Define Access Lists

```cisco
access-list 2 permit 172.31.0.0 0.0.0.255
access-list 2 permit 172.31.1.0 0.0.0.255

access-list 3 permit 172.31.2.0 0.0.0.255
access-list 3 permit 172.31.3.0 0.0.0.255

access-list 4 permit 172.31.4.0 0.0.0.255
access-list 4 permit 172.31.5.0 0.0.0.255
```

### Step 2: Configure Route-Map PBR

```cisco
route-map PBR permit 10
 match ip address 2
 set metric 50

route-map PBR permit 20
 match ip address 3
 set metric 70
 set metric-type type-1

route-map PBR deny 30
 match ip address 4

route-map PBR permit 40
```

### Step 3: Apply Redistribution

```cisco
router ospf 1
 redistribute eigrp 1 subnets route-map PBR
```

### Policy Explanation

**Sequence 10:**

- Matches 172.31.0.0/24 and 172.31.1.0/24.
- Redistributes them as OSPF External Type 2.
- Sets the metric to 50.

**Sequence 20:**

- Matches 172.31.2.0/24 and 172.31.3.0/24.
- Redistributes them as OSPF External Type 1.
- Sets the metric to 70.

**Sequence 30:**

- Blocks 172.31.4.0/24 and 172.31.5.0/24.
- Prevents these networks from being redistributed into OSPF.

**Sequence 40:**

- Permits all remaining EIGRP routes.
- Uses the default OSPF external metric of 20.
- Uses OSPF External Type 2 by default.

---

# 🔄 7. OSPF-to-EIGRP Route Redistribution

Implement reverse redistribution to allow selected OSPF networks to enter EIGRP AS 1.

### Allowed Networks

| Network | Redistribution Action |
|---|---|
| 20.0.0.0/8 | Permit |
| 30.0.0.0/8 | Permit |
| Other OSPF Networks | Deny |

### Step 1: Define Access Lists

```cisco
access-list 20 permit 20.0.0.0 0.255.255.255
access-list 30 permit 30.0.0.0 0.255.255.255
```

### Step 2: Configure Route-Map OTE

```cisco
route-map OTE permit 10
 match ip address 20
 set metric 2000 100 255 1 1500

route-map OTE permit 20
 match ip address 30
```

### Step 3: Apply Redistribution into EIGRP

```cisco
router eigrp 1
 redistribute ospf 1 metric 100000 100 1 1 1500 route-map OTE
```

### Route-Map Explanation

**Sequence 10:**

- Matches OSPF networks belonging to 20.0.0.0/8.
- Assigns a specific EIGRP metric:

| Metric Component | Value |
|---|---:|
| Bandwidth | 2000 |
| Delay | 100 |
| Reliability | 255 |
| Load | 1 |
| MTU | 1500 |

**Sequence 20:**

- Matches OSPF networks belonging to 30.0.0.0/8.
- Permits their redistribution using the default metric configured in the redistribution command.

**Important:** The implicit deny at the end of the route-map prevents all other unmatched OSPF routes from being redistributed into EIGRP.

---

# 🧠 8. Routing Policy Summary

R1 acts as the central redistribution point between EIGRP and OSPF.

### Bidirectional Redistribution

| Direction | Route-Map | Main Policy |
|---|---|---|
| EIGRP → OSPF | PBR | Selective redistribution with E1/E2 metrics |
| OSPF → EIGRP | OTE | Selective redistribution of 20.0.0.0/8 and 30.0.0.0/8 |

### Main Design Considerations

- Control routing information exchanged between routing domains.
- Prevent unwanted route advertisements.
- Apply different metrics based on source networks.
- Use route filtering to control redistribution.
- Maintain reachability between permitted networks.
- Avoid unnecessary routing information exchange.

---

# 🔍 9. Verification & Troubleshooting

The following Cisco IOS commands are useful for verifying the configuration.

### EIGRP Verification

```cisco
show ip eigrp neighbors
show ip eigrp topology
show ip route eigrp
show ip protocols
show ip route summary
```

### OSPF Verification

```cisco
show ip ospf neighbor
show ip ospf database external
show ip route ospf
show ip protocols
```

### Route Redistribution Verification

```cisco
show route-map
show ip route
show ip route eigrp
show ip route ospf
show ip protocols
```

### NAT Verification

```cisco
show ip nat translations
show ip nat statistics
show access-lists
```

### Connectivity Testing

```cisco
ping
traceroute
```

### Expected Verification Results

- EIGRP neighbors should establish successfully.
- OSPF neighbors should reach the FULL state.
- Permitted EIGRP routes should appear as external routes in OSPF.
- OSPF routes from 20.0.0.0/8 and 30.0.0.0/8 should appear in EIGRP.
- Denied networks should not be redistributed.
- NAT translations should be generated for permitted source networks.
- Default routes should be available in both routing domains.

---

# 🛠️ 10. Technologies & Tools

<div align="center">

![Cisco](https://img.shields.io/badge/Cisco-IOS-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![GNS3](https://img.shields.io/badge/GNS3-Network%20Simulation-0078D4?style=for-the-badge)
![EIGRP](https://img.shields.io/badge/EIGRP-Dynamic%20Routing-blue?style=for-the-badge)
![OSPF](https://img.shields.io/badge/OSPF-Multi--Area%20Routing-orange?style=for-the-badge)

</div>

| Category | Technologies |
|---|---|
| Network Simulation | GNS3 |
| Routing Protocols | EIGRP, OSPF |
| Routing Techniques | Redistribution, Summarization |
| Routing Policies | Route-Maps, ACLs |
| High Availability | EIGRP Stub |
| Network Services | NAT, PAT, Default Routing |
| Security | EIGRP MD5 Authentication, OSPF Authentication |
| Troubleshooting | Cisco IOS Show Commands, Ping, Traceroute |

---

# 📈 11. Learning Outcomes

Through this project, I gained practical experience in:

- Integrating multiple dynamic routing protocols.
- Understanding EIGRP and OSPF redistribution.
- Implementing bidirectional route redistribution.
- Designing selective route-map policies.
- Controlling OSPF external route types and metrics.
- Applying accurate manual route summarization.
- Configuring EIGRP Stub functionality.
- Propagating default routes across routing domains.
- Implementing NAT Overload for multiple internal networks.
- Configuring routing protocol authentication.
- Troubleshooting routing and connectivity issues.

---

# 📂 12. Repository Structure

```text
EIGRP-OSPF-Redistribution-and-Route-Policy/
│
├── README.md
│
├── Topology/
│   └── EIGRP-OSPF-Topology.png
│
├── Configurations/
│   ├── R1.txt
│   ├── R2.txt
│   ├── R3.txt
│   ├── R4.txt
│   ├── R5.txt
│   ├── R6.txt
│   └── R7.txt
│
└── Verification/
    ├── EIGRP-Verification.txt
    ├── OSPF-Verification.txt
    ├── Redistribution-Verification.txt
    └── NAT-Verification.txt
```

---

# 👨‍💻 Author

<div align="center">

## Ahmed Nawar

**Aspiring Network Automation Engineer | NOC | Networking**

Computer Science & Information Technology Graduate  
Menoufia University — Egypt

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect%20With%20Me-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-nawar-246513243)

[![GitHub](https://img.shields.io/badge/GitHub-Follow%20My%20Work-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AhmedNawar2003)

[![Email](https://img.shields.io/badge/Email-Contact%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nawarahmed652@gmail.com)

**Learning, Building, Troubleshooting & Automating Networks.**

</div>

---

<div align="center">

⭐ If you find this project useful, feel free to explore the repository and connect with me!

</div>
