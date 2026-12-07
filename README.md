<p align="center"><img src="assets/banner.svg" alt="AWS VPC: Two Networks That Must Talk" width="100%"></p>

| | |
|-|-|
| **Time** | 60-75 min |
| **Cost** | a few cents (two small servers for an hour) |
| **You need** | An AWS administrator user (the IAM lab), the AWS CLI v2 configured for it, Python 3 and a terminal |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** two separate private networks (VPCs) cannot talk to each other. You connect them privately with VPC peering, and you see what fails when one piece is missing.

| You start with | You finish with |
|----------------|-----------------|
| an analytics server that cannot reach the staging server in another VPC | a working peering connection with routes both ways and one firewall rule, proven by the server itself, and a clean teardown |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=ba7d1479" width="300" alt="Two networks connected by a peering link and routes on both sides"></p>

The analytics team needs their server to call the staging service by Monday, privately, never over the internet. Peering looks easy, but it fails silently when one piece is missing. You build it halfway, watch it fail, then finish it.

> [!IMPORTANT]
> **Your mission**
> - Look at two networks that cannot talk to each other
> - Create and accept a peering connection
> - Add the routes (both directions) and the one firewall rule that allows the call
> - Watch a server report, in its own tags, whether it can reach the other one
> - Tear everything down and prove it

**Time:** 60-75 min | **Cost:** a few cents (two small servers for an hour) | **You need:** an AWS administrator user, the AWS CLI v2 configured for it, Python 3 and a terminal.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **VPC** | your own private network inside AWS. Two VPCs cannot talk to each other by default |
| **VPC peering** | a private link between two VPCs, so servers can reach each other by private address |
| **route table** | the signposts of a subnet: "traffic for X goes through Y". Peering needs a signpost on **both** sides |
| **security group** | a firewall on a server. It must allow the caller's address |
| **CIDR** (`10.1.0.0/16`) | an address range. The two VPCs must not overlap |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Set the scene

1. **Fork** this repository, clone it, and build the two networks:

```bash
./setup.sh
```

Run it **without** `sudo`.

Everyone on the course shares one AWS account, so every name and tag carries **your handle** (your IAM user name, shortened). Print it once; wherever this page says `<handle>`, use that word. Never touch a resource that carries someone else's:

```bash
H=$(bash .lab/handle.sh); echo $H
```

You get **staging** (`10.1.0.0/16`, a server at `10.1.1.10` that answers HTTP on port 80) and **analytics** (`10.2.0.0/16`, a server at `10.2.1.10`). The analytics server calls `http://10.1.1.10/` every 20 seconds and **writes the result on its own tags**: `peer-http` is `ok` or `fail`, and `peer-checked` is the time of the last try.

2. Watch the tag (give the server a minute or two to install its little script):

```bash
aws ec2 describe-instances --filters Name=tag:student,Values=$H Name=tag:Name,Values=analytics-server Name=instance-state-name,Values=running \
  --query 'Reservations[0].Instances[0].Tags[?starts_with(Key,`peer`)].[Key,Value]' --output text
```

You should see two lines, `peer-checked` with a time and `peer-http` with the word `fail`. It says `fail`. Say why, before you touch anything: there are at least three reasons, in three different places.

> [!NOTE]
> **Think** Both servers have public IPs and sit in networks with an internet gateway. Why does the analytics server not simply call the staging server's public address? What is wrong with that when the security group is open to the internet?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - The peering connection

<p align="center"><img src="assets/gifs/recon.gif?v=362a8412" width="640" alt="Terminal recording: the staging and analytics VPCs with their CIDR ranges, and the analytics server reporting peer-http = fail"></p>

Create a peering connection **from the analytics VPC to the staging VPC** and **accept** it (you own both sides, so you accept your own request):

```bash
aws ec2 create-vpc-peering-connection --vpc-id <analytics vpc> --peer-vpc-id <staging vpc> --tag-specifications 'ResourceType=vpc-peering-connection,Tags=[{Key=lab,Value=aws-vpc-peering},{Key=student,Value=<handle>}]'
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id <pcx-...>
```

(Find the VPC ids with `aws ec2 describe-vpcs --filters Name=tag:student,Values=$H`.) Check its state: `pending-acceptance`, then `active`.

<details>
<summary>Show how to find the ids you need in Part 2 and 3</summary>

```bash
aws ec2 describe-route-tables --filters Name=vpc-id,Values=<a vpc id> --query 'RouteTables[].[RouteTableId,Associations[0].SubnetId]' --output text
aws ec2 describe-security-groups --filters Name=tag:student,Values=$H --query 'SecurityGroups[].[GroupId,GroupName]' --output text
```

Each VPC has one route table that the lab's subnet uses (it is the one with an association to a subnet) and a *main* one without. The second command lists the security groups, including `clippy-staging`. Or click: *VPC → Route tables*, and look at the VPC column.

</details>

> [!NOTE]
> **Think** What would have happened if both networks used `10.0.0.0/16`? Why does peering refuse overlapping address ranges, and what would you do in a company that has already done it?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - The firewall, then one route

1. On the **staging** server's security group (`clippy-staging`), allow **TCP 80 from `10.2.0.0/16` only**. One rule, nothing else.
2. In the **analytics** route table add the route `10.1.0.0/16` through the peering connection. **Only that route.**

```bash
aws ec2 create-route --route-table-id <analytics rtb> --destination-cidr-block 10.1.0.0/16 --vpc-peering-connection-id <pcx-...>
```

Wait about a minute and read the tag again. It is **still `fail`**. The request now finds its way to staging, the firewall lets it in, the server answers... and the answer has no way back.

> [!NOTE]
> **Think** The reply goes to `10.2.1.10`. Look at the staging route table. What does the staging subnet do with a packet for `10.2.0.0/16`? This is the single most common peering mistake.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - The second route

Add the missing route in the **staging** route table: `10.2.0.0/16` through the same peering connection. Wait for the next check (20 seconds) and read the tag again: `peer-http` is `ok`.

> [!NOTE]
> **Think** Peering is **not transitive**: if A peers with B and B peers with C, A cannot reach C through B. For ten VPCs you would need 45 peering connections and 90 routes. What AWS service replaces this, and what does it cost?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=f0d5a6cf" width="640" alt="Terminal recording: verify.sh checking routes in both directions and the firewall rule, ending with ALL CHECKS PASSED 7 of 7"></p>

```bash
./verify.sh
```

It reads the real peering connection (it must be active), both route tables, the staging security group (exactly one rule: TCP 80 from `10.2.0.0/16`) and the tag that the analytics server wrote about its own attempt. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** The peering stays `pending-acceptance`: you created it but did not accept it. The tag stays `fail`: check the three things in order, peering active, a route in each VPC, and the security group on the staging server (source `10.2.0.0/16`). `InvalidParameterValue` creating a route: check the CIDR. The tag does not exist yet: the analytics server needs a minute or two after `setup.sh` to install its script.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=73e8037a" width="640" alt="Terminal recording: teardown.sh deleting both VPCs and the role, then verify-teardown.sh ending with TEARDOWN VERIFIED 5 of 5"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It deletes the peering connection, both VPCs, the servers and the role. Then run `./verify-teardown.sh`.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `notes.md` with your commands and what you saw (optional)

**Questions to answer**

1. Show the route tables on both sides. Why does peering need a route in each VPC? What would you see if you added only one?
2. Peering is not transitive. If VPC A peers with B and B peers with C, can A reach C? What would you use instead for ten VPCs?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
