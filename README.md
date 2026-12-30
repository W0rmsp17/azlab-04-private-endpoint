# Take a storage account off the internet with a private endpoint

### VNet integration, private endpoints and private DNS, step by step

This tutorial switches off a storage account's public access completely, and has an Azure Function reach it privately from inside a virtual network. It's the fourth lab in a series ([valet key](https://github.com/W0rmsp17/azlab-02-valetkey), [API Management](https://github.com/W0rmsp17/azlab-03-apim)), but it stands on its own.

By the end you'll have:

- A VNet with two subnets: one handed to the Function App, one for private endpoints.
- A storage account with **public network access disabled**.
- A **private endpoint** giving that storage account a private IP inside your VNet.
- A **private DNS zone** so the storage account's normal name resolves to that private IP.
- A function that still works, now over a private path.

> **Learning by prediction.** At a few points you'll see a *Stop and predict* box. Make a guess before you run the step, then open the answer.

---

## Contents

1. [How private endpoints work](#1-how-private-endpoints-work)
2. [Build the network](#2-build-the-network)
3. [Storage account](#3-storage-account)
4. [Private endpoint and private DNS](#4-private-endpoint-and-private-dns)
5. [Put the function in the VNet](#5-put-the-function-in-the-vnet)
6. [Turn off public access and prove it](#6-turn-off-public-access-and-prove-it)
7. [Bonus: break the DNS, then fix it](#7-bonus-break-the-dns-then-fix-it)
8. [Bonus: private subnet, no default outbound](#8-bonus-private-subnet-no-default-outbound)
9. [Troubleshooting](#9-troubleshooting)
10. [Clean-up](#10-clean-up)

Before you clean up, [check yourself](#check-yourself) with five exam-style questions.

---

## 1. How private endpoints work

<!-- TODO: phone book analogy; public IP vs private IP; why DNS is the hard part; why you always use the normal name (TLS certificate), never the raw IP -->

## 2. Build the network

One VNet, `10.0.0.0/16`, with two subnets:

| Subnet | Range | Purpose |
| --- | --- | --- |
| `azlab-04-snet-func` | `10.0.0.0/24` | The Function App's VNet integration. It gets **delegated** to the Functions service later. |
| `azlab-04-snet-pe` | `10.0.1.0/27` | Private endpoints. |

![VNet address space with the two subnets](images/02-vnet-subnets.png)

**Why two subnets?** A delegated subnet is handed over to a platform service. The Functions service scales out on its own and grabs IPs from that subnet as instances come and go, so Azure keeps the whole subnet for it: nothing else, private endpoints included, can be placed there. It's a platform rule for isolation and IP control, not a routing need. Subnets in the same VNet reach each other through Azure's system routes with no setup.

**The /16 isn't a subnet.** It's the VNet's whole address space; subnets are carved out of it, leaving room to add more later.

**Azure keeps 5 addresses in every subnet**, not the usual 2:

| Address | Reserved for |
| --- | --- |
| `.0` | Network address |
| `.1` | Azure's default gateway |
| `.2`, `.3` | Azure DNS |
| last (`.255` in a /24) | Broadcast |

So a /24 gives 251 usable addresses, and a /27 gives 27.

**Settings left off:** virtual network encryption (VM-to-VM only), Azure Bastion, Azure Firewall and DDoS Network Protection (all cost money and aren't needed here), NAT gateway, NSG and route table (nothing to filter or route yet). On the function subnet, **untick *Enable private subnet*** for now; section 8 comes back to it.

<!-- TODO: remaining steps -->

## 3. Storage account

<!-- TODO -->

## 4. Private endpoint and private DNS

<!-- TODO -->

## 5. Put the function in the VNet

<!-- TODO -->

## 6. Turn off public access and prove it

<!-- TODO -->

## 7. Bonus: break the DNS, then fix it

<!-- TODO -->

## 8. Bonus: private subnet, no default outbound

<!-- TODO: the portal ticks this by default; tick it on the function subnet, predict what breaks, fix with NAT gateway or firewall -->

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |

## Check yourself

<!-- TODO -->

## 10. Clean-up

<!-- TODO -->

---

### Licence

[MIT](LICENSE)
