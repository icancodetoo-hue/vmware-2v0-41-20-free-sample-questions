# Professional VMware NSX-T Data Center (2V0-41.20) Free Sample Questions

Prepare for the **Professional VMware NSX-T Data Center** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/vmware/2v0-4120/).*

## Sample Questions

### Question 1

Which three different transport nodes could be configured in the data plane? (Choose three.)

- A) VM or Bare Metal NSX Edge
- B) vShield Edge VM
- C) Bare Metal server
- D) ESXi and Hyper-V
- E) NSX Edge VM on KVM
- F) ESXi and KVM

<details>
<summary>Click to reveal answer</summary>

**Answer: A) VM or Bare Metal NSX Edge and C) Bare Metal server and F) ESXi and KVM**
</details>

---

### Question 2

Which log is used to see a failed NSX-T installation of a VIB package on ESXi transport nodes?

- A) /var/log/vmware/eam/eam.log
- B) /var/log/esxupdate.log
- C) /var/log/syslog.log
- D) /var/log/hostd.Iog

<details>
<summary>Click to reveal answer</summary>

**Answer: B) /var/log/esxupdate.log**
</details>

---

### Question 3

Which two BGP configuration parameters can be configured in the VRF Lite gateways? (Choose two.)

- A) Route Aggregation
- B) Route Distribution
- C) Graceful Restart
- D) BGP Neighbors
- E) Local AS

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Route Aggregation and D) BGP Neighbors**
</details>

---

### Question 4

An NSX administrator has been tasked with deploying a NSX Edge Virtual machine through an ISO image.
Which virtual network interface card (vNIC) type must be selected while creating the NSX Edge VM allow participation in overlay and VLAN transport zones?

- A) e1000
- B) VMXNET2
- C) VMXNET3
- D) Flexible

<details>
<summary>Click to reveal answer</summary>

**Answer: C) VMXNET3**
</details>

---

### Question 5

A security administrator needs to configure a firewall rule based on the domain name of a specific application.
Which field in a distributed firewall rule does the administrator configure?

- A) Profile
- B) Source
- C) Service
- D) Policy

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Profile**
</details>

---

### Question 6

Which CLI command should be executed on a KVM hypervisor to retrieve the VM interface UUID?

- A) virsh dumpxml <VM Name> | grep interfaceid
- B) virsh get-interface <VM Name>
- C) virsh show <VM Name> | grep interfaceid
- D) virsh list-interface <VM Name>

<details>
<summary>Click to reveal answer</summary>

**Answer: A) virsh dumpxml <VM Name> | grep interfaceid**
</details>

---

### Question 7

Which statement is true regarding the audit user account? (Choose two.)

- A) The admin user must set the password for the audit account to log in to NSX Manager
- B) The administrator must run the set user audit password <password> command
- C) The audit user must be created and have its password changed to log into the NSX Manager
- D) The administrator must run the set audit user password <password> command
- E) The audit user has read-write access to the NSX Manager

<details>
<summary>Click to reveal answer</summary>

**Answer: A) The admin user must set the password for the audit account to log in to NSX Manager and B) The administrator must run the set user audit password <password> command**
</details>

---

### Question 8

An NSX administrator is planning to deploy a multi-tier routing topology in their NSX-T Data Center environment to provide north-south connectivity for the VMs.
Which routing component must be deployed?

- A) Tier-1 Gateway
- B) Edge Services Gateway
- C) Tier-0 Gateway
- D) Layer 2 Gateway

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Tier-0 Gateway**
</details>

---

### Question 9

An NSX administrator has configured a KVM hypervisor as a transport node.
Which kernel module on KVM implements a N-VDS?

- A) openvswitch
- B) etherswitch
- C) nsx-vswitch
- D) dvswitch

<details>
<summary>Click to reveal answer</summary>

**Answer: A) openvswitch**
</details>

---

### Question 10

Which CLI command shows syslog on NSX Manager?

- A) show log manager follow
- B) get log-file auth.log
- C) get log-file syslog
- D) /var/log/sysloq/syslog.log

<details>
<summary>Click to reveal answer</summary>

**Answer: C) get log-file syslog**
</details>

---

### Question 11

An NSX administrator is creating a Tier-1 Gateway configured in Active-Standby High Availability Mode. In the event of node failure, the failover policy should not allow the original failed node to become the Active node upon recovery.
Which failover policy meets this requirement?

- A) Non-Preemptive
- B) Preemptive
- C) Enable Preemptive
- D) Disable Preemptive

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Non-Preemptive**
</details>

---

### Question 12

An administrator has a requirement to have consistent policy configuration and enforcement across NSX-T instances.
What feature of NSX-T Data Center fulfills this requirement?

- A) Multi-hypervisor support
- B) Policy-driven configuration
- C) Load balancer
- D) Federation

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Federation**
</details>

---

### Question 13

An NSX Administrator has created a segment named WEB-LS from the NSX UI and noticed the segment is not realized on the KVM Transport node.
What are two possible causes for this issue? (Choose two.)

- A) The KVM Transport node has hardware issues and will not realize the WEB-LS Segment
- B) Since the Compute Manager is disconnected in NSX UI, the WEB-LS segment will not be realized on the KVM Transport Node
- C) The virtual machines running on the KVM Transport Node are connected to the WEB-LS segment, but are in Powered Off state
- D) The virtual machines running on the KVM Transport Node are not connected to the VDS
- E) The virtual machines running on the KVM Transport Node are not connected to the WEB-LS Segment

<details>
<summary>Click to reveal answer</summary>

**Answer: C) The virtual machines running on the KVM Transport Node are connected to the WEB-LS segment, but are in Powered Off state and E) The virtual machines running on the KVM Transport Node are not connected to the WEB-LS Segment**
</details>

---

### Question 14

A user is assigned these two roles in NSX Manager:
✑ LB Admin
✑ Network Engineer
What privileges does this user have in the system?

- A) read permissions on all networking services and full access permissions on load balancing features
- B) full access permissions on all networking services and full access permissions on load balancing features
- C) full access permissions on all networking services and read permissions on load balancing features
- D) read permissions on all networking services and read permissions on load balancing features

<details>
<summary>Click to reveal answer</summary>

**Answer: B) full access permissions on all networking services and full access permissions on load balancing features**
</details>

---

### Question 15

Which two statements are true about the implementation of multicast in NSX-T Data Center? (Choose two.)

- A) Multicast routing is implemented with PIM Sparse-Mode
- B) IGMP Snooping is used to populate multicast forwarding tables
- C) Tier-0 gateways can be the Rendezvous Point
- D) Multicast is supported in ESXi and KVM transport nodes
- E) An Edge can be the Rendezvous Point

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Multicast routing is implemented with PIM Sparse-Mode and B) IGMP Snooping is used to populate multicast forwarding tables**
</details>

---

### Question 16

Which profile must be attached to the ESXi cluster to prepare the host for NSX-T Data Center?

- A) Transport Node Profile
- B) Uplink Profile
- C) Switching Profile
- D) Host Profile

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Transport Node Profile**
</details>

---

### Question 17

What needs to be configured on a Tier-0 Gateway to make NSX Edge Services available to a VM on a VLAN-backed logical switch?

- A) Service interface
- B) Loopback Router Port
- C) Downlink interface
- D) VLAN Uplink

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Service interface**
</details>

---

### Question 18

Which two statements describe the characteristics of an Edge Cluster in NSX-T 3.0 Data Center? (Choose two.)

- A) can have a maximum of 8 edge nodes
- B) must have only active-active edge nodes
- C) can have a maximum of 10 edge nodes
- D) can contain multiple types of edge nodes (VM or bare metal)
- E) must contain only one type of edge nodes (VM or bare metal)

<details>
<summary>Click to reveal answer</summary>

**Answer: C) can have a maximum of 10 edge nodes and D) can contain multiple types of edge nodes (VM or bare metal)**
</details>

---

### Question 19

Which component does the hyperbus interface (vmk50) provide network connectivity to?

- A) containers running on ESXi/KVM transport nodes
- B) virtual machines and containers running across transport nodes
- C) virtual machines running on the same hypervisor
- D) virtual machines running in the same segment

<details>
<summary>Click to reveal answer</summary>

**Answer: A) containers running on ESXi/KVM transport nodes**
</details>

---

### Question 20

When a stateful service is enabled for the first time on a Tier-0 Gateway, what happens on the NSX Edge node?

- A) SR and DR doesn't need to be connected to provide any stateful services
- B) DR is instantiated and automatically connected with SR
- C) SR is instantiated and automatically connected with DR
- D) SR and DR is instantiated but requires manual connection

<details>
<summary>Click to reveal answer</summary>

**Answer: C) SR is instantiated and automatically connected with DR**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch 2V0-41.20 Practice Simulator**](https://mockingowl.com/exams/vmware/2v0-4120/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full 2V0-41.20 Exam**](https://mockingowl.com/exams/vmware/2v0-4120/)

---

*2V0-41.20 practice test, NSX-T professional exam, 2V0-41.20, NSX-T data center, VCP-NV 2020*
