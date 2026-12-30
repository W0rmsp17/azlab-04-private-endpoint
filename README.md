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

Create a storage account (for example `azlab04storage`; no hyphens allowed) in the same resource group: Standard, LRS. Use the same hardening as the valet key lab:

- **Storage account key access:** off, so only Entra ID sign-in works.
- **Default to Microsoft Entra authorization in the Azure portal:** on.
- **Permitted scope for copy operations:** same Entra tenant.
- **Public network access:** **leave it on for now**. You'll switch it off in section 6, once the private path works. Switch it off first and you lock yourself out too, even in the portal.
- **Private endpoint:** skip it on this screen. You'll build it on its own in section 4, so you see each piece.

Then give **yourself** Storage Blob Data Contributor on the account (with keys off, Owner alone can't upload), create a private container called `files`, and upload a small test file.

## 4. Private endpoint and private DNS

On the storage account, open **Security + networking** > **Networking** > **Private endpoints** > **Create private endpoint**.

![Storage account Networking page, Private endpoints tab](images/04-storage-private-endpoints-tab.png)

| Tab | Setting | Value |
| --- | --- | --- |
| Basics | Name | e.g. `azlab-04-pe-blob` (the NIC gets `-nic` added). Same resource group and region as the VNet |
| Resource | Target sub-resource | **`blob`**. Each storage service (blob, file, queue, table, dfs, web) needs its own endpoint; the function only reads blobs |
| Virtual Network | Subnet | **`azlab-04-snet-pe`** |
| Virtual Network | Private IP configuration | Dynamic. It picks a free address in the subnet and keeps it |
| Virtual Network | Application security group | None. An ASG is just a label for grouping NICs in NSG rules |
| DNS | Integrate with private DNS zone | **Yes**, creating `privatelink.blob.core.windows.net` in your resource group |

![Private DNS integration: Yes, new privatelink.blob.core.windows.net zone](images/04-private-dns-integration.png)

**Why the DNS tab is the important one.** The endpoint alone only gives the storage account a private IP. Something still has to make its normal name point there. Saying **Yes** creates the private DNS zone, adds an A record for your account, and links the zone to the VNet so resources inside it use those answers.

Select **Create**. Once it's deployed, open the new private DNS zone, `privatelink.blob.core.windows.net` > **Recordsets**.

<details>
<summary><b>Stop and predict:</b> the zone has an A record for your storage account. What IP is in it?</summary>

**`10.0.1.4`.** The NIC landed in `azlab-04-snet-pe` (`10.0.1.0/27`), and Azure keeps `.0` (network), `.1` (gateway) and `.2`/`.3` (DNS) in every subnet, so `.4` is the first address it can hand out. The /27 runs to `.31` (broadcast), so usable addresses are `.4` to `.30`. (Mask: `255.255.255.224`, last octet `11100000`.)
</details>

![privatelink.blob.core.windows.net record sets: A record azlab04storage → 10.0.1.4](images/04-dns-a-record.png)

<details>
<summary><b>Stop and predict:</b> public network access is still on. Does the function now reach storage the public way or the private way?</summary>

**The private way.** The zone is linked to the VNet, and the function's outbound DNS is inherited from the VNet, so when it looks up `<account>.blob.core.windows.net` it now gets `10.0.1.4`. The public door being open doesn't matter: the function never goes looking for it.
</details>

**Who sees the private answer?** Only resources using Azure's resolver inside a VNet linked to the zone (the virtual IP `168.63.129.16`). From your laptop, or any DNS server on the internet, Microsoft's public ones included, the same name still resolves to the public IP. Each VNet only sees the private zones linked to it.

## 5. Put the function in the VNet

Create a **Flex Consumption** Function App (Python) in the same resource group and region as the VNet, with a new user-assigned managed identity and GitHub deployment. VNet integration only works when the function and the VNet are in the **same region**.

**Inbound or outbound?** The function calling storage is *outbound* traffic. On the Function App's **Networking** page, *Private endpoints* is inbound (who can reach the function); what you want is **Outbound traffic configuration** > **Virtual network integration**. Pick `azlab-04-vnet` and **`azlab-04-snet-func`**. The portal may suggest the PE subnet; that's the storage account's room, not the function's.

![Function App outbound traffic configuration: VNet integration on azlab-04-snet-func](images/05-vnet-integration.png)

Note **Outbound DNS: Inherited (from virtual network)**. It matters in the bonus.

Then, as in the valet key lab:

| Setting | Value |
| --- | --- |
| Roles for the function's managed identity on the storage account | **Storage Blob Delegator** (request a user delegation key) and **Storage Blob Data Reader** (read the blob the link points to) |
| `FILES_ACCOUNT_URL` | `https://<storage-account>.blob.core.windows.net` |
| `FILES_CONTAINER` | `files` |
| `AZURE_CLIENT_ID` | The managed identity's **Client ID**, from the identity's own Overview page |
| Workflow | Add `remote-build: true` to the deploy step, or packages never install and the function doesn't appear |

**Baseline test.** Storage is still public, so before changing anything, prove the function works. **Functions** > `get_download_link` > **Get function URL**, add `&file=<blob-name>`, and call it. You should get a download link.

![Get Function URL panel](images/05-get-function-url.png)

Use the **default (Function key)** URL: it unlocks only this function. A host key unlocks every function in the app.

## 6. Turn off public access and prove it

On the storage account: **Security + networking** > **Networking** > **Public access** > **Disabled**. Now the only way in is the private endpoint.

<details>
<summary><b>Stop and predict:</b> call the function again. Does it still hand out a link? And does that link download from your laptop?</summary>

**The function still works; the link doesn't.** The function reaches storage privately (via `10.0.1.4`), so it can still get a delegation key and sign a link. But your laptop resolves the storage name to the **public** IP, and that door is now shut. Storage rejects the request before it even looks at the SAS:

![Browser: 403 AuthorizationFailure when opening the SAS link](images/06-laptop-403.png)

**Reading the error:** `AuthorizationFailure` here is the network block (the storage firewall). A bad or expired SAS says `AuthenticationFailed` instead.
</details>

### A real design snag

The valet key pattern hands links to people **on the internet**, but private storage only lets in callers inside the VNet. You can't have both as built:

| Option | How | Trade-off |
| --- | --- | --- |
| Allow specific IPs | *Enabled from selected networks* + your IP | Fixes it for you, not for everyone |
| Front Door Premium | Outsiders hit Front Door, which reaches storage over its own private link | Storage stays private; costs more |
| Stream through the function | The function reads the blob and returns it, no SAS | Simple, but every byte flows through the function |

An NSG doesn't help here: it filters traffic in your VNet, it can't let internet traffic into a storage account. This is the problem a later lab picks up.

## 7. Bonus: break the DNS, then fix it

DNS is where private endpoints usually go wrong in real life. Break it on purpose.

Open the private DNS zone `privatelink.blob.core.windows.net` > **DNS Management** > **Virtual Network Links**, and delete the link to `azlab-04-vnet`. **Leave the A record alone.** The record still exists; the VNet just can't see the zone any more.

![Private DNS zone Virtual Network Links: delete the link to azlab-04-vnet](images/07-vnet-link-delete.png)

<details>
<summary><b>Stop and predict:</b> what does the function's lookup of the storage name return now, and what happens when you call it?</summary>

Once the cached answer expires (the A record's TTL is only **10 seconds**), the lookup falls back to normal public DNS and returns the **public** IP. Public access is off, so the function's call to storage is refused. The function returns **`Could not create link`** with **`AuthorizationFailure`**: the same storage-firewall block your laptop hit in section 6, because the function is now coming in the public way too.

![Function response: Could not create link, AuthorizationFailure](images/07-dns-broken-error.png)

Nothing about the endpoint or the A record changed. Only whether the VNet can **see** the zone.
</details>

**Fix:** on the zone's **Virtual Network Links**, select **+ Add**. Any link name works (for example `azlab-04-vnet-link`); pick your subscription and `azlab-04-vnet` from the dropdowns. Leave *I know the resource ID* unticked (that's for VNets you can't browse to, such as another tenant's), and leave **auto registration** and **fallback to internet** off.

![Add Virtual Network Link: azlab-04-vnet, auto registration and fallback off](images/07-add-vnet-link.png)

Wait a few seconds for the TTL, then call the function again. You get a link back, with public access still off:

![Function response: a download link again](images/07-dns-fixed-link.png)

> **Fallback to Internet.** Each virtual network link has this setting, *Disabled* by default. When enabled, a lookup that finds **no record** in the private zone falls back to the public answer instead of failing. Handy when only some storage accounts have private endpoints; it doesn't help here, because public access is off.

> **Disconnect vs delete.** Removing the endpoint from the storage account's *Private endpoints* tab only **disconnects** it. The endpoint and its NIC stay in the resource group, can't be reattached, and block a new one with the same name. Delete the endpoint resource itself; its NIC is removed with it.

## 8. Bonus: private subnet, no default outbound

Subnets used to get **default outbound access**: a hidden, Microsoft-owned public IP that let anything in the subnet reach the internet without you setting anything up. Azure is retiring it. A **private subnet** has none, so outbound internet access must be granted explicitly (a NAT gateway is the recommended way). The portal notes that private subnet becomes the default selection for new virtual networks after 31 March 2026.

Open `azlab-04-vnet` > **Subnets** > `azlab-04-snet-func`, tick **Enable private subnet (no default outbound access)** and save. Leave the function's VNet integration alone.

![Edit subnet: Enable private subnet checkbox on azlab-04-snet-func](images/08-private-subnet-setting.png)

<details>
<summary><b>Stop and predict:</b> storage is reached over the private endpoint. Does the function still work? What else does it talk to?</summary>

**In this lab, it still worked**, even after restarting the Function App to force fresh connections: the call returned a download link with private subnet on and public access off.

Everything the code does stays off the internet. The managed identity token comes from a local endpoint the platform provides, the delegation key comes from storage over the private endpoint, and the signing happens inside the function.

Worth knowing: the code isn't the only thing that talks out. The Function App also uses its own host storage account and Application Insights, both reached the public way. This test only proved the HTTP call still works. If you want to go further, check whether new requests still show up in Application Insights.
</details>

**If something does break** after removing outbound access, the usual fix is to attach a **NAT gateway** to the subnet. It gives the subnet a controlled public IP for outbound traffic. Alternatively, add private endpoints for whatever else the app needs to reach.

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Function doesn't appear after deploy | Packages never installed | `remote-build: true` in the workflow |
| `AuthorizationFailure` (403) opening a SAS link from your laptop | Public network access is off; your laptop uses the public IP | Expected. See *A real design snag* (section 6) |
| Function can't reach storage after public access is off | DNS returns the public IP: zone not linked to the VNet, or no A record | Check the zone's **Virtual Network Links** and **Recordsets** |
| "A resource with that name already exists" when recreating the endpoint | The old endpoint was only disconnected | Delete the endpoint resource, then recreate |
| `401` after renewing a function key | The URL still has the old key, or the new key hasn't landed yet | Copy a fresh URL from **Get function URL**; restart the Function App if it persists |
| VNet integration fails | Function and VNet in different regions, or wrong subnet | Same region; use the function subnet, not the PE subnet |

## Check yourself

<!-- TODO -->

## 10. Clean-up

<!-- TODO -->

---

### Licence

[MIT](LICENSE)
