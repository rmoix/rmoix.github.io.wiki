# IPv4 Classes — Cheat Sheet

> **Quick reference for classful IPv4 addressing**

---

# IPv4 Classes

| Class | First Octet | Binary Prefix | Default Mask | CIDR | Network Bits | Host Bits | Networks | Hosts / Network | Typical Use |
|:----:|:-----------:|:-------------:|:------------:|:---:|:------------:|:---------:|----------:|----------------:|----------------|
| 🟩 **A** | **1–126*** | `0xxxxxxx` | 255.0.0.0 | /8 | 8 | 24 | 2⁷ = 128 (126 usable) | **16,777,214** | Very large networks |
| 🟦 **B** | **128–191** | `10xxxxxx` | 255.255.0.0 | /16 | 16 | 16 | 16,384 | **65,534** | Medium networks |
| 🟨 **C** | **192–223** | `110xxxxx` | 255.255.255.0 | /24 | 24 | 8 | 2,097,152 | **254** | Small networks |
| 🟪 **D** | **224–239** | `1110xxxx` | — | — | — | — | — | — | Multicast |
| 🟥 **E** | **240–255** | `1111xxxx` | — | — | — | — | — | — | Experimental |

---

# Memory Trick

```
0....... = Class A
10...... = Class B
110..... = Class C
1110.... = Class D
1111.... = Class E
```

---

# Address Layout

## Class A

```
Bit

0       8                     32
┌───────┬───────────────────────────────┐
│Network│             Host              │
└───────┴───────────────────────────────┘

0 NNNNNNN | HHHHHHHH HHHHHHHH HHHHHHHH

Network = 8 bits
Host    = 24 bits
```

---

## Class B

```
0              16                   32
┌──────────────┬───────────────────────┐
│   Network    │         Host          │
└──────────────┴───────────────────────┘

10 NNNNNNNNNNNNNN | HHHHHHHH HHHHHHHH

Network = 16 bits
Host    = 16 bits
```

---

## Class C

```
0                     24              32
┌─────────────────────┬───────────────┐
│       Network       │     Host      │
└─────────────────────┴───────────────┘

110 NNNNNNNNNNNNNNNNNNNNN | HHHHHHHH

Network = 24 bits
Host    = 8 bits
```

---

# First Octet Identification

| Binary | Decimal |
|---------|---------|
| `0xxxxxxx` | 0–127 |
| `10xxxxxx` | 128–191 |
| `110xxxxx` | 192–223 |
| `1110xxxx` | 224–239 |
| `1111xxxx` | 240–255 |

---

# Default Masks

| CIDR | Decimal |
|------|-----------------|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |

---

# Number of Networks

| Class | Formula | Result |
|-------|---------|--------|
| A | 2⁷ | 128 (126 usable) |
| B | 2¹⁴ | 16,384 |
| C | 2²¹ | 2,097,152 |

---

# Hosts per Network

| Class | Formula | Result |
|-------|----------|---------------:|
| A | 2²⁴ − 2 | 16,777,214 |
| B | 2¹⁶ − 2 | 65,534 |
| C | 2⁸ − 2 | 254 |

Why **−2**?

```
Host bits all 0  → Network Address
Host bits all 1  → Broadcast Address
```

---

# Reserved Ranges

| Address | Purpose |
|----------|-------------------------|
| 0.0.0.0 | This network |
| 127.0.0.0/8 | Loopback |
| 255.255.255.255 | Local Broadcast |

---

# Quick Recognition

| If first octet is... | Then it is... |
|----------------------|---------------|
| 10 | Class A |
| 75 | Class A |
| 130 | Class B |
| 172 | Class B |
| 192 | Class C |
| 200 | Class C |
| 230 | Class D |
| 250 | Class E |

---

# At a Glance

```
A   1–126      /8      16,777,214 hosts
B   128–191    /16         65,534 hosts
C   192–223    /24            254 hosts
D   224–239    Multicast
E   240–255    Experimental
```

---

### Notes

- 0.x.x.x is reserved.
- 127.x.x.x is Loopback.
- Modern networks use **CIDR**, so classful addressing is mainly historical, but still useful for learning subnetting and networking fundamentals.