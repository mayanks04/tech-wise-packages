# 📘 COMPLETE NETWORKING FOR DEVOPS

**(Basic → Intermediate → Advanced → Real-World)**

---

# 🧱 PART 1: NETWORKING BASICS (FOUNDATION)

## 1. What is Networking?

Networking is the practice of connecting systems so they can **communicate, share data, and services**.

In DevOps, networking ensures:

* CI/CD tools communicate
* Applications talk to databases
* Containers and pods connect
* Secure internet access

---

## 2. OSI Model (VERY IMPORTANT)

### 2.1 OSI Layers Explained

| Layer | Name         | What Happens      | DevOps Example |
| ----- | ------------ | ----------------- | -------------- |
| 7     | Application  | User interaction  | HTTP, REST API |
| 6     | Presentation | Encryption/Format | TLS, SSL       |
| 5     | Session      | Session control   | Auth sessions  |
| 4     | Transport    | Reliable delivery | TCP, UDP       |
| 3     | Network      | IP routing        | IP, Router     |
| 2     | Data Link    | MAC, ARP          | Switch         |
| 1     | Physical     | Hardware          | Cable          |

📌 **Memory Trick:**
`All People Seem To Need Data Processing`

---

## 3. TCP/IP Model

Simplified version used in real systems:

| TCP/IP         | OSI   |
| -------------- | ----- |
| Application    | 7,6,5 |
| Transport      | 4     |
| Internet       | 3     |
| Network Access | 2,1   |

---

## 4. IP Addressing

### 4.1 IPv4

* 32-bit address
* Example: `192.168.1.1`

### 4.2 Public vs Private IP

| Type    | Range             |
| ------- | ----------------- |
| Private | 10.0.0.0/8        |
|         | 172.16.0.0/12     |
|         | 192.168.0.0/16    |
| Public  | Internet routable |

📌 AWS VPC uses **private IPs**

---

### 4.3 CIDR Notation

```
10.0.0.0/16 → Network
/16 → Subnet mask
```

| CIDR | IPs    |
| ---- | ------ |
| /16  | 65,536 |
| /24  | 256    |
| /32  | 1      |

---

## 5. Ports & Protocols

### 5.1 What is a Port?

Port identifies **which application** should receive traffic.

### 5.2 Common Ports (MEMORIZE)

| Service        | Port |
| -------------- | ---- |
| HTTP           | 80   |
| HTTPS          | 443  |
| SSH            | 22   |
| DNS            | 53   |
| Jenkins        | 8080 |
| Kubernetes API | 6443 |

---

## 6. TCP vs UDP

### TCP

* Reliable
* Ordered
* Slower
* Used by HTTP, HTTPS

### UDP

* Fast
* No guarantee
* Used by DNS, streaming

---

## 7. DNS (DETAILED)

### 7.1 What is DNS?

DNS converts:

```
google.com → 142.250.x.x
```

### 7.2 DNS Records

| Record | Purpose      |
| ------ | ------------ |
| A      | Domain → IP  |
| CNAME  | Alias        |
| MX     | Mail         |
| TXT    | Verification |

### 7.3 DNS Resolution Flow

1. Browser cache
2. OS cache
3. DNS Resolver
4. Root server
5. TLD server
6. Authoritative server

📌 Kubernetes uses **CoreDNS**

---

# 🐧 PART 2: LINUX NETWORKING (DEVOPS CORE)

## 8. Network Interfaces

```bash
ip a
```

## 9. Routing

```bash
ip r
```

## 10. Socket & Port Monitoring

```bash
netstat -tulnp
ss -lntup
```

## 11. Connectivity Testing

```bash
ping
traceroute
curl -v
```

## 12. Packet Analysis

```bash
tcpdump
```

📌 Used in **production debugging**

---

# ☁️ PART 3: CLOUD NETWORKING (AWS)

## 13. VPC Architecture (DEEP)

### Components:

* VPC
* Subnet
* Route Table
* IGW
* NAT Gateway

### Public Subnet

* Route → IGW
* Has public IP

### Private Subnet

* Route → NAT
* No public IP

---

## 14. AWS Security

### Security Group

* Stateful
* Instance level

### NACL

* Stateless
* Subnet level

---

## 15. Load Balancers

| Type | Layer | Use          |
| ---- | ----- | ------------ |
| ALB  | L7    | HTTP routing |
| NLB  | L4    | TCP traffic  |

---

# 🐳 PART 4: DOCKER NETWORKING

## 16. Docker Network Types

| Network | Description  |
| ------- | ------------ |
| bridge  | Default      |
| host    | Host network |
| overlay | Multi-host   |

```bash
docker network inspect bridge
```

---

# ☸️ PART 5: KUBERNETES NETWORKING (ADVANCED)

## 17. Kubernetes Networking Rules

1. Pod has unique IP
2. Pod-to-Pod communication allowed
3. No NAT

---

## 18. Pod Communication Flow

```
Pod → CNI → Pod
```

---

## 19. Kubernetes Services (DEEP)

### ClusterIP

* Internal

### NodePort

* Node IP access

### LoadBalancer

* Cloud LB

---

## 20. kube-proxy

* Uses iptables/ipvs
* Load balances traffic

---

## 21. Ingress

* L7 routing
* TLS termination

---

## 22. CNI Plugins

* Calico (NetworkPolicy)
* Flannel
* Cilium (eBPF)

---

## 23. Network Policies

* Zero trust
* Pod-level firewall

---

# 🔐 PART 6: ADVANCED NETWORKING

## 24. TLS / SSL

* Certificates
* Handshake
* Encryption

---

## 25. NAT

* SNAT
* DNAT

---

## 26. Proxies

* Forward proxy
* Reverse proxy (Nginx)

---

## 27. Service Mesh (ADVANCED)

* Istio
* Linkerd
* mTLS
* Traffic shaping

---

# 🧪 PART 7: TROUBLESHOOTING (REAL WORLD)

## 28. Pod not reachable

Checklist:

* Service
* Endpoints
* NetworkPolicy
* Security Group

---

## 29. DNS Failure

```bash
kubectl exec -it pod -- nslookup service
```

---

## 30. Timeout Issues

* Route table
* NAT
* Firewall
* SG

---

# 🎯 PART 8: INTERVIEW & PRACTICE

## Must-Know Questions

* Explain Kubernetes networking
* How DNS works
* Difference between ALB & NLB
* How NAT works

---

# 🗺️ STUDY PLAN (RECOMMENDED)

### Week 1

* Basics + Linux

### Week 2

* AWS + Docker

### Week 3

* Kubernetes Networking

### Week 4

* Security + Troubleshooting

---
