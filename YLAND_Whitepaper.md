# YLAND Whitepaper

## Turning Real Business Into Verifiable Credit

**YLAND Digital Commerce & Verifiable Trust Infrastructure**

---

## Abstract

Many businesses have real revenue, loyal users and a good reputation, yet have no affordable way to let anyone verify these business facts. The business data the outside world sees today can only be accepted on trust in whoever publishes it: whatever the publisher says is what the number is.

YLAND is a tool for recording and presenting business data. It does not vouch for any data and does not process data in any way. Business data is generated at the moment a payment, login or download happens, and is recorded in YDA, a single on-chain unit of account. Records are sealed periodically, anchored on-chain and stored permanently; after that they cannot be rewritten, withdrawn or deleted. Anyone can verify them with public data and open-source tools, without having to trust YLAND.

YLAND is infrastructure and is not controlled by any company: its technology is built by an open technical community and carried out by a Technical Committee that members join through public contributions; its rules can only be decided through community consensus and voting.

YLAND starts with the software and game industries, where revenue can be captured directly, and first achieves business disclosure that does not depend on trust. On top of verifiable business data, it can extend to many more applications, such as product sales and financing through dividend rights.

---

# Chapter 1 The Problem: Trustworthy Business Data Is Missing

## 1.1 The Trust Barrier Facing Good Businesses

Listed companies have a mature social credit infrastructure: accounting firms, investment banks, exchanges and regulation. Their performance can be continuously observed and assessed by the market.

Outside the listed-company system are a great many businesses that have provided high-quality products and services for years. They have real revenue, loyal users and a good reputation, yet lack a way to build credit that is **affordable, accumulates over time, and can be independently verified by outsiders**.

## 1.2 The Trust Gap in Today's Business Disclosure

The core evidence a business uses to prove its value is real business data: actual revenue, number of paying users, fulfilment and so on. But the business data the outside world sees today can only be accepted on trust in whoever publishes it: whatever the merchant or platform says is what the number is. From creation to display, a business report usually passes through several steps that outsiders cannot see:

![Business data from creation to display](figures/whitepaper-disclosure-chain.svg)

Imagine an outsider sees "Revenue this month: 5 million" on a page. Following this chain, they would ask one question after another, and today not one of them can be checked by the outsider alone:

| # | Question | What it is about |
|---|---|---|
| Q1 | Did this revenue come from real business, or was it made up by the merchant or the platform? | Authenticity of the source |
| Q2 | Is only the good-looking part disclosed, with the decline hidden? | Completeness |
| Q3 | Will the number published today be changed or deleted in the back office tomorrow? | Tamper-resistance of history |
| Q4 | Is what I am shown the same underlying record as what others are shown? | Consistency |
| Q5 | If the platform shuts down or the page goes offline, does the evidence survive? Can I verify it without the platform's tools? | Independent verifiability |
| Q6 | Are numbers like user counts and activity inflated? | Authenticity of behavioural data |
| Q7 | Will my own purchase history be made public for the sake of transparency? | Privacy |

## 1.3 Information Asymmetry and the Cost of Trust

Because there is no verification mechanism that does not rely on centralized endorsement, businesses cannot build external credit cheaply from their real performance, and outsiders can only obtain transparent, accurate information by paying for costly due diligence.

This is the problem YLAND sets out to solve: **using blockchain bookkeeping to turn a business's real operations into an objective record that cannot be tampered with and can be independently verified.**

---

# Chapter 2 The Solution: Verifiable Business Bookkeeping

## 2.1 The Core Principle: On-chain ≠ Verifiable

First, a widely misunderstood premise:

> **On-chain ≠ verifiable.** Writing a hash on-chain only proves that "this string of digits has not changed since that moment". It does not prove that the facts it stood for were true in the first place.

"The data is on-chain, so it is true" confuses two things: **tamper-evidence** and **truth at the source**. A chain guarantees that once a record is formed it cannot be rewritten; it cannot guarantee that what happened in the real world at the moment the record was formed was true.

Putting data on-chain is therefore not the goal but the means of making records tamper-proof. YLAND's principle is to **reduce the steps that require trust to a minimum**, and to design different collection and verification paths for different kinds of data.

## 2.2 What YLAND Is: It Only Records and Presents

YLAND is simply a tool that records and presents business data: it does not produce data and does not judge data; it only records facts objectively. Every purchase and every use of a service on YSTORE automatically generates a record at the moment it happens. Records come from the business itself, without any adjustment or embellishment. They are written to a public blockchain on schedule and stored in a permanent storage network; after that no one can modify, delete or withdraw them, YLAND included. Every step from the business event to the on-chain record leaves a trace that can be checked.

- **No endorsement.** YLAND does not vouch for any merchant or any data. Whether data can be trusted is shown by public data and independent verification, not by YLAND's word.
- **No judgement.** YLAND publishes all core metrics in full, including YDA usage, supply and circulation, and does not judge whether the data is healthy.

## 2.3 YDA: A Single Yardstick for Business

**What it is**

YDA is an on-chain unit of account issued by YLAND's BVI entity. Payments on YSTORE are denominated in YDA, and merchants' revenue is recorded in YDA.

**Why it is needed**

To keep business data independent of centralized institutions, it has to be recorded on a blockchain; and on-chain bookkeeping needs a single on-chain unit as its yardstick. That unit is YDA. With all revenue measured by the same yardstick:

- **Comparable and summable.** Every merchant's revenue is in YDA, so merchants can be compared directly and all revenue can be added up.
- **Cross-checkable.** The total YDA credited on-chain each day must equal the sum of the public per-transaction details; any mismatch can be spotted by anyone (§2.5).

**Issuance**

- The amount of YDA issued is determined by an undisclosed formula, which estimates future demand for YDA from the payment volume previously completed on YLAND.
- The hash of the formula is written on-chain; if the formula is changed afterwards, the hash no longer matches.
- Each issuance batch comes with a zero-knowledge proof showing that the batch was computed with that deterministic formula and that there was no over-issuance, without revealing the formula itself.
- Newly issued YDA is minted to a system account.

**Boundaries**

- YDA is used for recording only.
- **YDA is not traded at any venue outside the system.**
- YDA does not represent any right to income. YDA holders do not share in the revenue of any service, and holding YDA does not in itself generate any return.
- YLAND publishes YDA usage, supply and circulation. Every issuance batch and every revenue credit is an on-chain event, so anyone can recompute these metrics from the chain on their own.

## 2.4 Three Kinds of Data, Classified by Where the Evidence Lives

The business data YLAND records falls into three kinds, according to where the evidence is:

| | Happens on-chain | Evidence on-chain | Evidence off-chain |
|---|---|---|---|
| Includes | Merchant revenue credited in YDA | Per-transaction details of confirmed revenue; number of orders; number of paying users | Registered users, DAU, MAU, downloads, etc. |
| How it is produced | It is itself an on-chain transaction, executed by a contract under public rules | Each record is written into a data tree and anchored on-chain; the sum of per-transaction amounts and the on-chain credited total cross-check each other | Observation records from the account system and the store, likewise sealed and anchored on-chain |
| What anyone can verify | Read the chain directly: whether it happened, how much, to whom | Whether a record was altered or left out (self-check by the parties involved), and whether totals match the chain | Whether a record was altered after it was formed; faking costs grow in proportion to scale (§2.6) |

The further left, the less trust is needed in anyone. YLAND is designed so that **all revenue data falls into the first two kinds**: revenue credits happen on-chain, and the evidence for per-transaction details is on-chain. The number of paying users looks like a user metric but is really a transaction metric — the deduplicated count of payers — so it is in the first two kinds as well.

Data of the third kind is for display only and does not affect anyone's money. "Merchants inflating their numbers" is thereby reduced from a fatal flaw to a matter of appearances.

## 2.5 The Payment Path: Making the Money Itself the Ledger

Revenue can fall into the first two kinds only if the payment goes through YLAND's payment channel. The payment path is therefore not a peripheral add-on but the entry point to the whole trust system.

**How merchants get paid.** A merchant app creates an order through a standard HTTP API and opens YSTORE's payment screen; the user pays inside YSTORE's screen, and YSTORE then notifies the merchant to deliver. **The merchant never touches a wallet or private key and has no signing capability at any point.** Integration costs about the same as integrating a mainstream payment provider and works for Unity, Unreal, native PC and web games alike.

**How users pay.** Users are ordinary internet users who pay on YSTORE's payment screen, just like shopping at any online store. Where a payment goes:

![How a payment becomes an on-chain record](figures/whitepaper-one-payment.svg)

**How a payment becomes on-chain bookkeeping.** During the refund period, a payment can be refunded to its original method. Once the refund period has ended and reconciliation shows no anomaly, the payment is confirmed as revenue and credited to the merchant on-chain in YDA. The amount and confirmation time of every item of confirmed revenue are published one by one; the total YDA credited on-chain to each app each day must equal the sum of these per-transaction details; and the paying user can check at any time whether their own payment has been counted.

## 2.6 Data Whose Evidence Is Off-chain: Pushing Faking Costs Up in Proportion to Scale

Registered users, DAU, MAU, downloads and similar data are not in the payment path and cannot prove themselves on-chain. For this kind of data, the goal is to push the cost of faking from "changing a number" up to a real expense proportional to the scale of the fake. The key is: **authentication happens on the YSTORE account side, not on the merchant app side.** Code inside a merchant app cannot simply claim "a user was active"; YSTORE's account system is what counts.

| Metric | Source | Definition |
|---|---|---|
| Registered users | YSTORE account system | Counted once when an account first logs in to an app successfully |
| DAU / MAU | Session confirmation by the account back end | When the app is opened or brought back to the foreground, the user logs in through the YSTORE account and the account back end confirms the session is valid; counted once per "account × app" on its first confirmation of the day. MAU is deduplicated separately, not summed from DAU |
| Downloads | Download-completion records from YSTORE (§3.1) | Deduplicated per "account × app"; downloads without login are not counted |

The meaning thus changes from "the merchant claims N active users" to "YSTORE observed N accounts successfully logging in to this app". Faking N daily active users requires N real accounts logging in continuously. DAU means the account entered the app that day; it does not indicate usage time.

## 2.7 Sealing: Records Cannot Be Rewritten, Withdrawn or Lost

All records go into a **verifiable log**: sealed periodically, anchored on-chain and stored permanently. From then on, records can only be appended, never deleted or changed, and they will not disappear. This does not rest on anyone's promise but is guaranteed by cryptographic structures and a public blockchain, and anyone can check it for themselves. The whole structure has three layers:

![Trust layer overview: two layers of trees, Arweave and on-chain roots](figures/whitepaper-trust-layer-overview.svg)

### 2.7.1 Data Trees: One Leaf per Record

Each metric of each app has its own data trees, with periods set by the metric's definition: one revenue tree per month, one DAU tree per day, one MAU tree per month, and one permanent tree each for cumulative registrations, cumulative paying users and deduplicated downloads. An item of confirmed revenue, a full refund, an account's activity on a given day, a download — each is one leaf.

- **A leaf is a hash in a fixed format.** Fields are laid out in a fixed byte format and then hashed. The format is specified down to the byte and published with versions; old versions never change, and anyone using the same format computes the same leaf.
- **All leaves are public.** If only the root and "how many records there are" were published, outsiders could not tell whether the leaves were one record copied many times. So all leaf hashes added in each period are published in a manifest, and anyone can use it to recompute the root, check for duplicates, and look up whether a particular record is present.
- **Revenue trees commit directly to amounts.** Besides a hash, each node of a revenue tree commits to the subtotal of amounts of all leaves beneath it, and the root contains the total. When a month's revenue tree closes, its root contains that month's final revenue; a single day's revenue can also be proven against the root with a handful of nodes.
- **Data trees are append-only.** New records can only be added at the end, so "size this period − size last period = additions this period", and this subtraction cannot be faked.

### 2.7.2 The Log Tree: Chaining Every State Into One Append-only Sequence

At the end of each period, every data tree produces a **commitment record**, which is appended to YLAND's single log tree. By default each period is one day.

- **Sealed by the clock, not by record count.** Every data tree in use produces exactly one commitment record per period, even if there is no new data that period. Time is a fact visible from outside: if records are missing for any period, anyone can notice.
- **Consistency proofs.** Each period can produce a consistency proof against the previous one: the new log tree is an extension of the old tree, and the old part is untouched. Anyone can compute the proof from public material; there is no need to rely on YLAND to provide it.
- **Each app can be verified on its own.** An app's commitment records for a period form one contiguous segment in the log tree, and it can be proven that this segment is all of its records for that period. Verifying one app only needs a slice of a few KB, and no record within it can be hidden.

### 2.7.3 Storing and Anchoring Each Period

![How each period is sealed, stored and anchored on-chain](figures/whitepaper-sealing-flow.svg)

At the end of each period, the data trees and the log tree are updated, yielding the roots for the period. Then two things happen: the data is stored on Arweave, and the roots are written on-chain.

**Data stored incrementally on Arweave.** Arweave is a permanent storage network: data written to it is kept indefinitely and anyone can download it. Each period stores only what is new in that period: every new record, the roots and sizes of each tree for the period, and the consistency proof that this period merely appends to the previous one. Each period's data names the previous period's number and storage location. The periods therefore form a chain, and from any period one can trace back, period by period, to the first. Each period is also attached to the previous one by its consistency proof, so changing any period makes it inconsistent with the periods before and after it, and the whole chain of evidence breaks. Arweave alone is thus enough to find the full history, without needing an index from YLAND.

**Roots written to an on-chain contract.** Arweave keeps the data, but the data cannot by itself show that it is the original. The on-chain contract establishes which copy is the original: each period's log tree root is written to a smart contract on a public blockchain, cannot be changed once written, and is kept permanently with the blockchain. The log tree root is the fingerprint of all data for the period, aggregated from the root of every data tree for that period, and therefore locks every record up to that period. However much data there is, only this one fingerprint needs to be written per period. It is recorded by all nodes of the network, anyone can read it, and no one can change it. The same write also records where the period's data is stored on Arweave, so the data for any period can be found directly from the chain by its period number.

**The result.** The complete raw data is on Arweave and the basis for judging authenticity is on-chain; neither is in YLAND's hands. Anyone who wants the data for any day can get it at any time. Verification works from two directions:

- **Recorded data is exactly as recorded.** With the open-source verification tools, anyone can easily verify any single record or any period: the tools fetch the data from Arweave, read the roots from the chain and compare them automatically (§2.8).
- **Nothing that should have been recorded was left out.** Every user who has paid can use their own order to check whether that payment was counted (§2.7.4). If any payment is left out, the user who made it can discover this themselves.

Even if YLAND stops operating, the data can still be downloaded and still be verified.

### 2.7.4 Self-check by the Parties Involved: Every User Is a Witness

Merkle trees have a well-known gap: if a record is excluded from the tree entirely, an inclusion proof will never reveal it. YLAND closes the gap by **computing leaves with the user's own derived salt**, rather than with a random value generated by YLAND (derivation described in §2.9).

![Self-check: was my payment counted?](figures/whitepaper-self-check.svg)

As a result, **every user is a witness to these records**: without trusting YLAND or needing its help, they can confirm for themselves that each of their purchases has been faithfully written into the on-chain record. If any payment is left out or altered, the person involved can discover it and present the evidence to any third party.

**Done with a click on a web page.** Every step above — obtaining the order's derived salt, computing the leaf, downloading the manifest from Arweave and searching it, and producing evidence that can be handed to a third party — is handled by open-source tools that YLAND provides. Users just click on a web page and need no knowledge of cryptography. The tools read the public blockchain and Arweave directly, without going through YLAND's servers; the code is open source, so anyone can review it and run it themselves, or skip the tools and compute everything from the public formats (§2.8).

Revenue is therefore bound by three constraints at once: **on-chain anchoring** (cannot be changed), **per-transaction details** (anyone can recompute each app's daily and monthly revenue), and **self-check by the parties involved** (cannot be left out).

## 2.8 Verification: Independent of YLAND

Verification depends neither on YLAND nor on any centralized institution. All public data can be obtained directly from the blockchain and the storage network, without going through YLAND's servers and without YLAND's consent or cooperation. Even if YLAND stops operating, these records still exist and can still be verified.

| Layer | Contents | Carries trust? |
|---|---|---|
| Public data | On-chain anchors, leaf-hash manifests, commitment records, data stored on Arweave | Yes — the root of trust, fully open |
| Open-source verification tools | Command-line tools and a purely static web verifier, reading the public blockchain and Arweave directly | Yes — independent of any YLAND service |
| YLAND convenience layer | One-click verification, status display on pages | No — only for convenience |

Verifiers can independently check: whether the manifest matches the on-chain digest, whether tree sizes match the published numbers, whether the log is continuous, whether any period is missing, and whether a single record is in the tree.

The verification tools and all other trust-related code are open source; anyone can review their logic, run them and reach conclusions independently. Nothing in the mechanism depends on YLAND.

## 2.9 Privacy: Verifiable Does Not Mean Reconstructible

While making data public, YLAND protects privacy through de-identification and pseudonymization. Sensitive information such as user identity and purchase contents is published only after irreversible hashing: the outside world can verify that records are complete and unaltered, but cannot reconstruct anyone's private information.

1. **Manifests contain only hashes.** Each line is a 32-byte hash, one-way and irreversible. Verifiers can recompute roots, check sizes and verify whether a record is present, but cannot read "who bought what".
2. **Revenue details contain no identity.** Only the app, amount and time — no payer, order number or purchased item.
3. **Pseudonyms are derived level by level.** Each user has a random anonymous root identifier for each app, and identifiers for each scenario are derived from it; records of the same user on different days cannot be linked. The whole mechanism has no key that YLAND must safeguard, so there is no "one leak de-anonymizes every user".
4. **Evidence reveals only the one key needed.** Proving that a record was omitted requires handing over only that record's derived salt; the rest of the purchase history cannot be uncovered from it.

Note that **pseudonymous is not anonymous**: consumers can use public data to verify that their purchase history has been faithfully recorded.

## 2.10 Why It Must Be On-chain

Why not "a database plus hashes published on a website"? Because **even if the records are faithful from start to finish, a purely off-chain approach cannot let outsiders verify that for themselves.** Suppose an outsider wants to verify that "an app's confirmed revenue in March was 5 million":

| Question | Database + website publication | YLAND |
|---|---|---|
| Was this data fixed in March, or made up yesterday? | The publication time is written by the platform's server; there is no way to tell | On-chain timestamp; settled with a single query |
| Were other March orders excluded? | "The copy as it was in March" cannot be obtained | Full manifest + self-check by the parties involved |
| Two people receive different hashes | "A caching issue"; no third party can arbitrate | The chain has a single state; a fork is structurally impossible |
| The platform is acquired and the publication page is taken down | Historical verifiability drops to zero | On-chain anchors + permanent storage on Arweave, independent of YLAND |

> With a purely off-chain approach, an outside observer cannot tell faithfully recorded data from data changed after the fact. Once it is on-chain, anyone can check for themselves whether a record has been changed.

## 2.11 Answers to the Seven Questions

| # | Question | Answer | Mechanism |
|---|---|---|---|
| Q1 | Did the revenue come from real business? | Revenue credits in YDA happen on-chain, and the evidence for per-transaction details is on-chain; the details are public and can be checked by on-chain reconciliation and self-check by the parties involved | §2.4, §2.5 |
| Q2 | Is a decline being hidden? | Per-transaction details are public; leaves are computed with users' derived salts, so omitted records can be detected by the parties involved | §2.5, §2.7 |
| Q3 | Will it be changed tomorrow? | On-chain anchors + consistency proofs; deleting or altering past records is exposed immediately | §2.7 |
| Q4 | Is everyone shown the same record? | The chain has a single state; a data fork is structurally impossible | §2.10 |
| Q5 | Does the evidence survive if YLAND stops operating? Can I verify it myself? | Permanent storage on Arweave + open-source verification tools, independent of YLAND | §2.8 |
| Q6 | Are user counts and activity inflated? | Authentication happens on the YSTORE account side, so faking costs grow in proportion to scale; such data is for display only and does not affect money | §2.6 |
| Q7 | Will my purchase history be made public? | Only hashes and identity-free details are public; pseudonyms are derived level by level, and evidence reveals only one record | §2.9 |

---

# Chapter 3 Putting It Into Practice: Entities, Technical Community and Rules

YLAND runs on technology and public rules, not on the will of any company or individual. Rules are enforced by on-chain smart contracts, and every change to the rules is also recorded on-chain; no party can unilaterally change the system's rules, its technical implementation, or the way data is recorded.

## 3.1 Operating Entities

YLAND is operated jointly by a British Virgin Islands (BVI) entity and a Hong Kong entity. The two entities are tools needed for YLAND to run smoothly; they do not own YLAND. Their actions are all on-chain or in public data and are bound by the mechanisms described in Chapter 2; YLAND's technical development and decisions are led by the community (§3.2, §3.4).

### 3.1.1 The BVI Entity: YLAND's Founder

YLAND (BVI) CO., LIMITED is YLAND's founder and is responsible for issuing YDA and other on-chain assets of YLAND.

Its issuance power is bound by on-chain mechanisms. The hash of YDA's issuance formula is registered on-chain, and every issuance batch comes with a zero-knowledge proof showing that the batch was computed with that formula (§2.3). The amount issued cannot be decided arbitrarily, and any later change to the formula would be detected. Every issuance batch is an on-chain event, and anyone can recompute YDA supply and circulation.

It does not operate YSTORE and does not handle users' payments. In creating and changing rules, it holds only one fifth of the five-party vote as founder and cannot pass any rule on its own (§3.4).

### 3.1.2 The Hong Kong Entity: Bookkeeping and YSTORE

The Hong Kong entity is responsible for bookkeeping and for building and operating YSTORE. YSTORE is the first payment and sales platform, selling services such as AI tools and online games to users. Users pay on YSTORE, merchants collect payment through YSTORE, and business data is generated along the way (§2.5).

Every record it writes must be sealed each period, stored on Arweave, have its root written on-chain, and be open to verification by anyone (§2.7, §2.8). Once a record is written, even the entity itself cannot change it.

It does not issue YDA. Nor is YSTORE the only entry point: other payment and sales platforms can connect under the same rules, and the business data they generate is recorded, sealed and verified in the same way.

## 3.2 The Technical Community and the Technical Committee

Every mechanism in Chapter 2 must ultimately become running code and contracts: data trees and the log tree, the storing and anchoring of each period, the open-source verification tools, and the issuance proofs for YDA. Who builds these systems, and how to make sure the builders cannot use that position to change the rules, is key to whether YLAND can remain trustworthy in the long run. YLAND's answer is: **building is open to everyone, execution is carried out by a committee that members join through contributions, and rules are decided only by consensus.**

### 3.2.1 The Technical Community: Open to Everyone

The **YLAND Technical Community** is open to anyone; its participants are called **community members**. Community members can:

- submit code to fix bugs and implement new features;
- review others' code and take part in security audits of the contracts and systems;
- write and improve the open-source verification tools so that more people can verify data themselves;
- put forward improvement proposals and take part in discussing them.

All discussion takes place in public. Community members are recognized for their publicly recorded contributions, not distinguished by identity: what each person has done can be found in the public record.

**Improvement proposals.** Technical improvements are put forward as improvement proposals. Each proposal has a public number and states what it solves, how it is implemented and how it affects the existing system; it is implemented after public discussion and evaluation by the Technical Committee. A proposal that only improves the implementation without changing system rules goes through this technical process alone; anything that touches system rules must first reach issue consensus and then pass a five-party vote (§3.4). The technical process cannot be used to bypass the rule-making procedure.

### 3.2.2 The Technical Committee: Open Co-creation

The **Technical Committee** is made up of community members who have contributed to the Technical Community. YLAND hopes as many community members as possible will take part in optimizing and upgrading the system, so the Technical Committee is open to every community member who makes public contributions: membership comes from public contributions, not from identity or investment.

- **First members.** The first members of the committee come from the protocol's initial developers.
- **Joining by contribution.** A community member whose code merged, or issues resolved, in YLAND's open-source repositories after review by committee members meets the public threshold may apply to join. Applicants who meet the threshold join by default, unless a majority of committee members object and publish their reasons.
- **Annual review.** Members are reviewed once a year. A member who has made public contributions in the past year keeps their seat unless two thirds of the members agree, with published reasons, to ask them to leave; a member who has made no contributions in the past year needs the agreement of a majority of the members to stay.
- **Reconsideration and removal by five-party vote.** A rejected applicant may request reconsideration by five-party vote, and any committee member can be removed by five-party vote (§3.4.4). Such votes are held directly, without first reaching issue consensus. The committee's composition is therefore not decided by the committee alone.

The Technical Committee is responsible for turning the technical and governance designs in this whitepaper into working systems and for their continued evolution. Its duties include:

- **Building and architecture**: building the system and implementing the technical architecture;
- **Solution design**: selecting and justifying technical solutions;
- **Workload assessment**: objectively assessing implementation workload;
- **Quality and security**: code quality assessment and security review;
- **Emergency response**: identifying emergencies and issuing temporary measures (§3.4.5);
- **Rule-solution assessment**: assessing the technical feasibility of rule solutions, and submitting solutions of its own.

**The committee executes rules; it does not make them.** It only executes rules that have been adopted, plus time-limited emergency measures. If the people who build the system could also decide the rules, they could use their building role to change the rules; keeping the two apart means the committee's power comes only from adopted rules.

### 3.2.3 Funding and Transparency

10% of YLAND's revenue is allocated to the Technical Committee, ring-fenced for building and upgrading the system and for rewarding community members' contributions. The use of these funds is published on-chain.

The Technical Committee's meeting minutes, resolutions and spending are all public. What the committee did, why, and how much it spent can be checked by anyone.

## 3.3 YLAND Membership

YLAND members play an important role in building YLAND and can take on building many of the services within YLAND. A membership is represented by an on-chain NFT; accounts holding YLAND memberships form the "YLAND Members" group in the five-party vote, voting according to the number of memberships held, with each membership carrying equal weight (§3.4).

**Fixed total supply.** There are 21 million YLAND memberships in total, all produced one by one through on-chain auctions run by a smart contract; no more will ever be issued.

**Auction rules.**

1. **The first membership.** Anyone may bid. Once a bid becomes the highest and is not exceeded for 24 hours, the bidder obtains the first membership.
2. **Each subsequent membership.** A bid must be higher than the previous membership's final price, and each raise must be at least one thousandth of the previous final price. Once the highest bid is not exceeded for 24 hours, the bidder obtains a membership.
3. **Instant win.** A bid of 150% or more of the previous final price wins a membership immediately, without waiting the full 24 hours.
4. **Minting and transparency.** For each completed sale, the contract immediately mints a membership NFT to the winner, and the auction for the next membership begins. Every bid and sale is public on-chain, and auction proceeds go to YLAND.

The price of every membership is set by public bidding; the rules are written in the contract and are the same for everyone. YLAND memberships can be transferred.

## 3.4 YLAND Rules

The YLAND Rules set out how system rules are created and changed, who votes on them, and how they are executed. Changing a rule goes through three steps in order: first, a system issue is raised and recognized by a vote of verified registered users; next, the relevant rights holders or the Technical Committee submit a solution; finally, a five-party vote decides whether the solution is adopted. Adopted rules are executed by the Technical Committee.

### 3.4.1 Rules Arise From Issues

**Change only to solve an issue.** System rules may be created, amended or repealed only on the basis of solving a known system issue. A system issue means an operational anomaly in the system, a governance failure, or a phenomenon that conflicts with current rules. Reaching issue consensus is a necessary precondition for changing any rule.

**Stable during normal operation.** While the system is operating normally, rules stay stable: without issue consensus, no new rule is created and no current rule is modified.

If rules changed frequently, participants could not make long-term decisions based on them. Making "there is a recognized issue" the precondition for any change means rules do not change at the will of any one party, and every change can be traced back to a publicly numbered issue.

### 3.4.2 Raising and Recognizing System Issues

A system issue must first be raised by someone and then recognized by a vote of verified registered users. There are two ways to raise an issue and only one way to recognize it.

**Two ways to raise an issue.** A system issue may be raised by the Technical Committee or by a joint petition of verified registered users. Each system issue has a public number. Whoever raises it, it counts as issue consensus only once it is recognized by the vote below.

**Recognition: one account, one vote.** Whether a system issue stands is decided by verified registered users, one account one vote. Issue consensus is reached if either condition is met:

1. more than 50% of the accounts on the voter roll support it; or
2. the number of accounts voting reaches 20% of the roll, and more than 70% of them support it.

"Is it an issue?" is decided by number of accounts, not by assets or contributions: a party with more assets cannot start a rule change for its own benefit.

**Who is eligible to vote.** Verified registered users are accounts that have completed real-name verification on YSTORE, including both users and merchants. So that the vote reflects people who actually use YSTORE, only active accounts are put on the roll:

- **User accounts**: made at least one payment on YSTORE in the 6 months before the vote starts;
- **Merchant accounts**: had at least one item of revenue confirmed in the 6 months before the vote starts.

Payments and confirmed revenue are trust data that has already been sealed and anchored on-chain (§2.7), so the roll is computed from the public record, not designated by anyone.

**Delegation.** An account on the roll may delegate its vote to another account on the roll:

- delegation and revocation are both signed by the delegator with their own key, and can be revoked at any time;
- a delegate cannot delegate further;
- if the delegator votes themselves, their own vote counts and the delegated vote is void;
- how many delegations each account has received is fully public.

**The roll is snapshotted when voting starts.** When voting starts, the roll, each account's weight and the delegation relationships are fixed together and do not change during the voting period; the roll total is taken from the snapshot. Every account can check whether it is on the roll and whether its weight is correct (§3.4.4).

### 3.4.3 What a Solution Must Specify

Once issue consensus is reached, the relevant rights holders or the Technical Committee may submit a solution. A solution must include:

1. the number and content of the corresponding issue consensus;
2. the specific method and steps of execution;
3. testing and evaluation criteria, stating the review cycle; a single cycle may not exceed 2 years, and long-term solutions beyond 2 years must be broken into interim targets;
4. a financial and resource budget: implementation cost and how it is shared among the parties;
5. the rule's life cycle, stating separately the conditions for determining that the issue is solved (keep or end the rule), partly solved (amend and refine the rule), or cannot be solved or has caused negative effects (repeal the rule);
6. the signature of the proposer or co-proposers.

Every rule carries its own evaluation criteria and exit conditions. After taking effect, a rule is reviewed each cycle: if it solved the issue, it is kept or ended; if it only partly solved it, it is amended; if it cannot solve it or has side effects, it is repealed under the conditions written in advance, rather than staying in the system forever. This is the rule's built-in self-review mechanism.

### 3.4.4 Solutions Are Decided by a Five-Party Vote

A solution becomes a formal rule only after passing a five-party weighted vote. Headcount decides "is it an issue?"; weight then decides "how to solve it".

#### The Five Parties and Weights Within Each Group

The five parties are YLAND's Founder, YLAND Members, Contributors, Verified Registered Users and Consensus Voters, each holding 20% of the total weight. The first four groups represent four different kinds of participation: the founder, those who invested to obtain memberships, those who generate earnings for users, and the users themselves; the fifth group, Consensus Voters, are those who were on the side of the final result in previous votes. No single party can pass a rule on its own.

Within each group, the group's 20% is divided among its members on the basis shown below:

| Group | Members | How weight is divided within the group |
|---|---|---|
| YLAND Founder | The BVI entity (§3.1.1) | Holds the group's entire 20% |
| YLAND Members | Accounts holding YLAND memberships (§3.3) | By number of memberships held, each membership equal |
| Contributors | Those who generate earnings for verified registered users, such as app developers whose apps let users earn income | By the size of the earnings generated: the more verified registered users earn through it, the greater the weight |
| Verified Registered Users | Accounts that have completed real-name verification on YSTORE, including merchants (§3.4.2) | By amount of YDA held: the more held, the greater the weight |
| Consensus Voters | Accounts that were on the side of the final result in previous five-party votes | See below |

#### How the Consensus Voters' Weight Is Divided

After each five-party vote, the accounts on the side of the final result become that vote's Consensus Voters: if the solution passed, those who voted for it; if it failed, those who voted against it. Their judgement matched the final outcome and represents consensus already formed, so they carry an extra share of voting power in later votes. The Consensus Voters group's 20% is divided as follows:

1. half (10%) goes to the Consensus Voters of the most recent five-party vote;
2. the other half (10%) is split equally among the Consensus Voters of each earlier five-party vote;
3. the share allocated to each vote is divided among that vote's Consensus Voters in proportion to the voting power they cast at the time.

For example, if the current vote is the 4th five-party vote: the Consensus Voters of the 3rd vote share 10%; the 1st and 2nd votes get 5% each, each divided among that vote's Consensus Voters in proportion to their voting power at the time. In addition:

- At the first five-party vote there are no Consensus Voters yet, so the first four parties hold 25% each.
- When only one five-party vote has been held, its Consensus Voters receive the whole 20%.
- The ballots and result of every vote are public on-chain (see below), so anyone can compute the Consensus Voters roll and weights from the public record.

#### How Votes Are Counted

Once each group has set each member's weight, all five groups count votes by the same rules:

1. **For counts as for, against counts as against.** If a member votes for, their share of weight counts as for; if against, as against.
2. **Not voting is not counted.** The share of a member who does not vote counts neither for nor against.
3. **Not counted by group as a whole.** A group's votes do not all count as "for" just because most of the group voted for; each member's share is counted separately.
4. **Multiple roles vote separately.** The same person may vote in different groups under different roles.
5. **The snapshot governs.** Each group's roll and weights are snapshotted when voting starts and do not change during the voting period.

For example, in the YLAND Members group: if all members vote, with 70% of the weight for and 30% against, the group contributes 14% for and 6% against; if members holding only half of the weight vote, 70% for and 30% against, the group contributes 7% for and 3% against, with the remaining 10% not voting.

#### Conditions for Adoption

Adding up the for and against votes of the five groups separately, a solution is adopted if either condition is met:

1. total for exceeds 50% of the total weight; or
2. the weight voting (for plus against) reaches 30% of the total weight, and for is more than 70% of the weight voting.

Take the following vote as an example:

| Group | For | Against | Not voting |
|---|---|---|---|
| YLAND Founder | 20% | 0 | 0 |
| YLAND Members | 7% | 3% | 10% |
| Contributors | 4% | 8% | 8% |
| Verified Registered Users | 2% | 1% | 17% |
| Consensus Voters | 6% | 2% | 12% |
| Total | 39% | 14% | 47% |

Total for is 39%, not more than 50%, so the first condition is not met. The weight voting is 53%, above 30%; for is about 74% of the weight voting, above 70%. The second condition is met, and the solution is adopted.

#### Votes Can Be Publicly Verified

Issue-consensus votes and five-party votes use the same approach as trust data (§2.7): records are stored on Arweave and their fingerprints written on-chain.

1. **Before voting, the roll goes on-chain.** The voter-roll snapshot lists every eligible account with its group, weight and delegation relationships. Accounts on the roll appear only as anonymous identifiers, with no real-name information (§2.9). The full roll is stored on Arweave and its fingerprint written to an on-chain contract. Once anchored, the roll cannot be added to or removed from.
2. **During voting, voters sign for themselves.** Each ballot states the issue number, the roll snapshot number and the chosen option, and is signed by the voter with their own key. Keys are held by users themselves, not custodied by YSTORE, so no one can vote in someone else's name. Votes can be changed during the voting period, with the last ballot counting. After submitting each ballot, the voter receives a receipt signed by YSTORE stating which ballot was received.
3. **After voting, the ballots go on-chain.** When voting ends, all signed ballots are stored on Arweave, and the ballots' fingerprint and the tally are written to an on-chain contract.

In this way, three kinds of people can each check for themselves:

- **Anyone can independently verify the tally**: verify every ballot's signature, check that every voting account is on the roll and that no one voted twice, then add up the ballots; the result must match the result on-chain. A forged ballot lacks the voter's signature and is caught during verification.
- **Voters can confirm their vote was counted faithfully**: find their own ballot among the published ballots and confirm that the option was not changed. If it cannot be found, the receipt they hold is evidence that the ballot was dropped and can be shown to any third party.
- **Those who did not vote can confirm no one voted for them**: search the published ballots for their own account and confirm that no ballot was cast in their name.

YLAND provides open-source tools for all of these checks, which can be done with a click on a web page. The tools read the public blockchain and Arweave directly, without going through YLAND's servers; anyone may also skip the tools and compute everything from the public formats (§2.8).

### 3.4.5 Execution and Emergency Response

**Executed by the Technical Committee.** Adopted rules are executed by the Technical Committee. The Technical Committee does not make rules; contract upgrades and parameter changes may only execute adopted rules, and take effect after public notice through a timelock.

**Emergency measures are time-limited.** When the system shows an operational anomaly, a governance failure, or a phenomenon that conflicts with current rules, the Technical Committee has the right and the duty to publicly identify the system issue and issue temporary measures. A temporary measure is valid for no more than 72 hours; after publicly stating its reasons, the Technical Committee may renew it, each time for no more than 72 hours, at most until the consensus vote on the issue ends; the number of renewals is public.

Issue consensus and five-party votes take time, and emergencies cannot wait, so temporary measures are needed. The time limit and renewal conditions ensure that temporary measures can only bridge the gap until the consensus vote ends and cannot become long-term rules that bypass voting.

**Specific parameters.** The voting periods for each vote, the number of co-signers needed to raise a system issue, the timelock duration for on-chain changes and so on are set by implementing rules and made public.

---

# Chapter 4 Vision: More Applications Built on Verifiable Business

Once verifiable business data exists, its uses go beyond disclosure. A business history that is continuous day by day from day one, that no one can change and that anyone can verify can be shown directly to anyone who needs it: partners use it to decide whether to work together, users to decide whether to pay, investors to decide whether to invest. They verify it themselves, rather than relying on the operator's screenshots, reports or claims.

The most direct use is financing. Many small businesses have stable cash flow but cannot borrow or attract investment: they have no assets to pledge, and outsiders have no way to confirm that their revenue is real. With verifiable revenue, a business can offer a certain share of its revenue over a future period as dividend rights to raise funds. Both things investors care about now have answers that do not depend on trust: whether the revenue is real is verified directly against past on-chain records (Chapter 2); whether dividends will be paid as agreed is handled by a contract — when each item of revenue is confirmed, the agreed share goes straight into a dividend pool and is distributed to holders by their holdings, never passing through the operator's hands.

Two scenarios illustrate this.

## 4.1 A Physical Store: A Coffee Shop

A corner coffee shop accepts bookkeeping in YDA. Customers pay as usual and do nothing extra; every cup of coffee paid for becomes a record that is sealed and anchored on-chain each period.

After a year, the coffee shop has a business record that anyone can verify:

- daily and monthly sales, and how they change with seasons and holidays;
- how many distinct accounts have paid there in total;
- how many times each customer has paid on average — that is, whether customers come back.

None of these numbers are self-reported by the coffee shop; they are aggregated from every real payment. The shop cannot change them, the cash register system cannot change them, and YLAND cannot change them either.

This record has many uses. If the coffee shop is a franchise of a chain brand, the headquarters and the franchisee can use it to verify the shop's real performance; landlords and suppliers no longer need to judge from impressions whether the shop is stable before renewing a lease or granting payment terms.

**Financing with cash flow.** The owner wants to open a second shop. With more than a year of sales records in which every cup can be verified, they can offer a certain share of the next two years' revenue as dividend rights to raise funds. Investors do not need to read reports prepared by the owner; they directly verify monthly sales, the number of paying customers and how often customers return. After financing, the coffee shop's business remains public day by day, and investors can see at any time whether revenue is in line with expectations without waiting for the owner's quarterly report; dividends are split off automatically as each item of revenue is confirmed.

Online stores work the same way. A store's sales volume and repeat customers, which used to rely on e-commerce platforms' statistics or the owner's claims, can now also become public, independently verifiable records and be used for financing in the same way.

## 4.2 Software and Games: A Small Game Studio

A small game studio launches its game on YSTORE. Every item of its revenue, every paying user, daily and monthly active accounts and every download are recorded as they happen and sealed and anchored on-chain each period (Chapter 2).

After two years of operation, this business history can be shown to many people:

- **Publishers and distribution channels.** To find out whether the game's retention and monetization are real, they used to rely on back-office screenshots provided by the developer. Now they can look directly at the on-chain record: monthly revenue and MAU since launch, cumulative paying accounts, and how these change with version updates.
- **Advertisers.** What they care about is real users. Active accounts are authenticated by YSTORE's account system, so faking one daily active user takes one real account actually logging in (§2.6); user numbers are no longer whatever the developer says they are.
- **Players.** Before buying a membership or topping up, they can see whether the game is still being actively run and whether its revenue is growing or declining. A game that has been operating steadily for a long time no longer needs marketing to prove it will not suddenly shut down.

The studio has no finance department and cannot afford an audit, yet the business data it presents is as credible as a large company's. It is recognized on the basis of its product's real performance, not company size or marketing spend.

**Financing with cash flow.** The studio wants to make a sequel, so it can offer a certain share of the current game's future revenue as dividend rights to raise funds. Investors see the game's real monthly revenue, MAU and cumulative paying users since launch; after financing, the game's business remains public day by day, and dividends are split off automatically as each item of revenue is confirmed.

Other apps work the same way. Some apps are valuable because they help users earn money, such as AI apps that help users find income opportunities: how much income users earned through them is likewise an on-chain record. Developers can thus prove the value they create and take part in YLAND's governance on that basis (§3.4.4).

In both scenarios, the basis for financing shifts from "trusting this business" to "business facts that anyone can verify". However small a business is, as long as its business is real, it has a chance to obtain funding on the strength of its own business record.

---

## Closing Remarks

YLAND is not yet another "data on-chain" narrative. It sets out to do a few concrete things:

1. **Make financial facts the ledger itself.** Revenue is not written down in some ledger; it is the state of the payment itself.
2. **Make records impossible to rewrite.** Here the chain provides three things: unforgeable time, irrevocable records and a single sequence of records.
3. **Turn trustworthy business data into credit.** An independently verifiable business history can support sales, financing and many more applications.
4. **Let rules belong to consensus, not to any individual.**

YLAND starts with the software and game industries, where revenue can be captured directly, and will gradually expand to more industries: as long as a business's operating facts can be recorded transparently and verified independently, it can build credit on those facts. Trustworthiness no longer depends on what some company says, but is verified first-hand by every participant.

> Let great products be discovered.
>
> Let real business be recorded.
>
> Let long-term value be verified.

---

## Important Notice

This whitepaper describes YLAND's philosophy, methods and future plans and does not constitute any commitment; the mechanisms it describes may be adjusted through the rule-making procedure. This whitepaper does not constitute an offer, solicitation or recommendation of any security, investment product or financial service. The services described herein may not be available in some jurisdictions.

**Disclaimer** (outline; final terms to be settled by legal counsel)

1. Nature of YLAND: YLAND objectively records business data, does not vouch for any merchant or data, and does not constitute investment advice.
2. Limits of the data: on-chain records only guarantee that a record has not been altered after it was formed; they do not prove whether a merchant's business is healthy, whether it has other revenue outside the platform, or whether there is a real person behind an account. For records not self-checked by the parties involved, wholesale omission cannot be ruled out.
3. YDA: YDA is used for recording only; YLAND makes no promise as to its value.
4. Vision: Chapter 4 describes possible directions for applications and does not mean that the corresponding services are or will be provided.
5. Technical risks: risks related to smart contracts, blockchains and Arweave, and accounts and private keys.
6. Rule changes and emergency response: rules may change through the procedure in §3.4; some functions may be suspended during emergency measures.

---

# Appendix A Glossary and Parameters

## A.1 Glossary

| Term | Meaning |
|---|---|
| YDA | An on-chain unit of account issued by the BVI entity, used for recording only; merchant revenue is recorded in YDA (§2.3) |
| YSTORE | The first payment and sales platform, operated by the Hong Kong entity (§3.1) |
| Confirmed revenue | A payment confirmed as merchant revenue after its refund period ends and reconciliation shows no anomaly; every payment ends as either confirmed revenue or a full refund (§2.5) |
| Trust data | Business data that has been sealed, anchored and stored and can be publicly verified (§2.7) |
| Consistency proof | A proof that the new log tree is an extension of the old one and the old part has not been altered (§2.7) |
| Derived salt | A random value derived level by level from the user's own anonymous root identifier and used to compute leaves; users use it to self-check and provide evidence (§2.7, §2.9) |
| YLAND membership | An on-chain NFT membership credential; 21 million in total, produced one by one through auctions (§3.3) |
| Technical Community / community member | YLAND's technical community, open to anyone, and its participants (§3.2) |
| Technical Committee | The body made up of community members who have made public contributions and open to the community, responsible for building and upgrading the system and executing adopted rules (§3.2) |
| Verified registered user | An account that has completed real-name verification on YSTORE, including merchants; one account one vote in issue consensus, weighted by YDA held in the five-party vote (§3.4.2, §3.4.4) |
| Contributor | Someone who generates earnings for verified registered users, voting by the size of the earnings generated (§3.4.4) |
| Issue consensus | The vote, one account one vote among verified registered users, that recognizes a system issue (§3.4.2) |
| Consensus Voter | An account that was on the side of the final result in a previous five-party vote (§3.4.4) |
| Five parties | YLAND Founder, YLAND Members, Contributors, Verified Registered Users, Consensus Voters (§3.4.4) |

## A.2 Parameters

| Category | Parameter | Current value |
|---|---|---|
| Governance | Time limit for temporary emergency measures | 72 hours; renewable, 72 hours each time, at most until the issue-consensus vote ends |
| Governance | Issue-consensus threshold | Support from more than 50% of accounts on the roll; or 20% turnout with more than 70% of voting accounts in support |
| Governance | Five-party vote threshold | Support from more than 50% of total weight; or 30% of weight voting with more than 70% of the weight voting in support |
| Technical Committee | Funding | 10% of YLAND's revenue |
| Membership | Total YLAND memberships | 21 million |
| Membership | Time the highest bid must stand | 24 hours |
| Membership | Minimum raise | One thousandth of the previous final price |
| Membership | Instant-win threshold | 150% of the previous final price |
| Trust data | Sealing and anchoring frequency | Once a day |
| Trust data | Refund period | Set by the payment platform; currently 7 days |
