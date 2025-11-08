# 🚀 How to Completely Remove a Node from a Rook Ceph Cluster in Kubernetes (Without Breaking Anything)
**By Dhinakaran J — SRE | Kubernetes & Ceph Enthusiast | Sharing lessons from the world where reliability meets reality.**

---

If you’ve ever managed a **Rook Ceph** storage cluster on Kubernetes, you know it’s built for resilience. But there comes a day when one node has to go — maybe it’s misbehaving, due for maintenance, or being replaced by a newer one.

Sounds simple?
Not quite.

Removing a Ceph node the wrong way can lead to **PG inconsistencies**, **data rebalancing storms**, or even **downtime**.

Let’s fix that.
Here’s the **battle-tested method** to remove a node *completely* and *safely* — the way real SREs do it in production.

---

## 🧠 Before You Start — Check the Cluster’s Health

This is non-negotiable.

Run:

```bash
kubectl -n rook-ceph exec -it deploy/rook-ceph-tools -- ceph status
kubectl -n rook-ceph exec -it deploy/rook-ceph-tools -- ceph health detail
```

✅ Proceed only if you see `HEALTH_OK`.
⚠️ If you spot warnings like `PG_DEGRADED`, `OSD_DOWN`, or `HEALTH_WARN`, **stop here**.
Fix those first — removing a node from a sick cluster is asking for trouble.

> 💡 **Pro tip:** Always operate from a healthy cluster baseline. Ceph rewards patience; rushing breaks things.

---

## 🪜 Step 1 — Identify the Node and Its OSDs

Find out which OSDs live on the node you plan to remove.

```bash
kubectl -n rook-ceph exec -it deploy/rook-ceph-tools -- ceph osd tree
```

Example output:

```
ID  CLASS  WEIGHT  TYPE NAME     STATUS  REWEIGHT
0   hdd    0.87    host node1
1   hdd    0.87    host node2
2   hdd    0.87    host node3
```

👉 Note down the **hostname** (e.g., `node3`) and its **OSD IDs**.

---

## 🚫 Step 2 — Mark the OSDs Out

Tell Ceph to stop writing new data to them:

```bash
ceph osd out <osd-id>
# Example
ceph osd out 2 3
```

This starts the data migration away from that node.

---

## ⏳ Step 3 — Wait for Data Rebalance

Ceph now quietly re-homes your data.

Keep an eye on progress:

```bash
ceph status
```

Wait until all PGs are clean and you see **`HEALTH_OK`** again.
This can take minutes or hours — don’t rush it.

---

## 🧹 Step 4 — Remove the OSD Deployments from Kubernetes

1️⃣ **Scale down** the OSD deployment for a graceful stop:  
```bash
kubectl -n rook-ceph scale deploy rook-ceph-osd-<osd-id> --replicas=0
```

2️⃣ **Verify** the OSD pods are gone:  
```bash
kubectl -n rook-ceph get pods -o wide | grep osd
```

3️⃣ **Check if it’s safe to destroy:**  
```bash
ceph osd safe-to-destroy <osd-id>
```
Only proceed if the output says `yes`.

4️⃣ **Purge the OSD:**  
```bash
ceph osd purge <osd-id> --yes-i-really-mean-it
```

5️⃣ **Delete the deployment** from Kubernetes:  
```bash
kubectl -n rook-ceph delete deployment rook-ceph-osd-<osd-id>
```

> 💡 *Why this order?* Scaling down first prevents sudden pod kills; purging ensures Ceph forgets the OSD; deleting the deployment cleans Kubernetes resources.

---

## 🪶 Step 5 — Clean the CRUSH Map

Remove the OSDs and their auth keys:

```bash
ceph auth del osd.<id>
ceph osd rm <id>
```

Then remove the node from Ceph’s CRUSH map:

```bash
ceph osd crush remove <hostname>
```

At this point, Ceph officially forgets that host ever existed.

---

## 💔 Step 6 — Drain and Delete the Node from Kubernetes

Time to say goodbye.

```bash
kubectl drain <node-name> --ignore-daemonsets --delete-local-data
kubectl delete node <node-name>
```

Your Kubernetes cluster is now clean.

---

## 🧼 Step 7 — Zap the Disks on the Removed Node

If you’re reusing that hardware, you’ll want the disks fresh and Ceph-free.

Disks can be zapped safely with:

```bash
DISK="/dev/sdX"

# 1. Wipe the partition table
sgdisk --zap-all $DISK

# 2. If it’s an SSD, discard blocks (faster)
blkdiscard $DISK

# 3. Update the OS about the changes
partprobe $DISK
```

> ⚙️ **Caution:** Double-check your disk path before running these commands to avoid wiping the wrong drive.

---

## 📊 Verify Everything

```bash
ceph status
```

✅ You should see:  
- `HEALTH_OK`  
- No reference to the removed node  
- Expected OSD count

Congratulations — your cluster just survived surgery.

---

## 🧭 Quick Summary

| Step | Action | Command |
|------|---------|----------|
| Pre-check | Verify Ceph health | `ceph status` |
| 1 | Identify node OSDs | `ceph osd tree` |
| 2 | Mark OSDs out | `ceph osd out <id>` |
| 3 | Wait for rebalance | `ceph status` |
| 4 | Scale down, check safe-to-destroy, purge & delete deployment | `kubectl scale/delete`, `ceph osd purge` |
| 5 | Remove from CRUSH map | `ceph auth del`, `ceph osd rm`, `ceph osd crush remove` |
| 6 | Drain & delete node | `kubectl drain/delete` |
| 7 | Zap disks | `sgdisk`, `blkdiscard`, `partprobe` |

---

## 🔚 Final Thoughts

Removing a node from a **Rook Ceph** cluster isn’t just another maintenance task — it’s a test of patience, precision, and trust in your cluster’s design.

When done right, it’s poetry in motion: data rebalances flawlessly, OSDs retire gracefully, and your cluster stays rock-solid — like nothing ever happened.

That’s the beauty of **Ceph and Kubernetes** working together — *resilience by design, recovery by default.*

So the next time you need to decommission a node, don’t panic.
Follow this checklist, let Ceph do its magic, and you’ll walk away with a healthier, cleaner, and more balanced cluster.

Because great SREs don’t just keep systems running —
they make complex recoveries look effortless. 💪

If this guide helped you, tap ❤️ and share it with your fellow engineers — you might just save someone’s night during their next on-call.

---

## 🧑‍💻 About the Author

Hi, I’m **Dhinakaran J** — a **Site Reliability Engineer at the National Payments Corporation of India (NPCI)**, where I help power the heartbeat of India’s payment ecosystem by ensuring every transaction is **reliable, scalable, and secure**. 💳⚙️

My journey into SRE began with one simple curiosity: *why do systems fail — and how can we make them stronger?* That question turned into a passion for **cloud-native infrastructure**, **resilient architecture**, and **distributed storage** that can withstand anything.

Today, I work hands-on with **Kubernetes**, **Rook Ceph**, **Argo CD**, **Prometheus**, **Grafana**, **MinIO**, **RKE**, **Docker**, and **Jenkins**, building automated, self-healing, and observable systems that keep India’s financial backbone running 24x7.

When I’m not fine-tuning clusters or debugging workloads, I’m exploring open-source projects, mentoring engineers, and writing **practical DevOps stories** to make complex systems simple, visual, and fun to learn.

💬 **Follow me on Medium** for hands-on guides about Kubernetes, Ceph, Argo CD, and reliability engineering — based on *real production experience*, not just theory.

📎 **Connect with me on LinkedIn:** [linkedin.com/in/dhinakaran-j-1b777832b](https://linkedin.com/in/dhinakaran-j-1b777832b)
Let’s talk reliability, open source, and everything cloud-native. 🌩️
