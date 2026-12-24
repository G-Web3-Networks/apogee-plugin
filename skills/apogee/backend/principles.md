---
name: backend-principles
description: How to think about an Apogee backend. What it answers, what it decides, and the one thing that must never happen
---

# Backend principles

**The backend** is the developer's own server and database. It takes users' signed requests and answers each one through its Apogee service, Apogee's program beside it, which runs the app's logic and records each request it confirms with Apogee. On the deployment's schedule, or sooner when the backend says so, the service seals the open batch: Prime Fleet checks it and, in Production, proves it, and the vault, a contract on Ethereum that holds users' funds, accepts it.

The backend answers a user at once. Proving and settlement follow, at the pace batches are sealed. So the backend is always ahead of the proofs, and the proofs are ahead of Ethereum. That is normal: the others catch up.

One thing must never happen. The backend tells a user "confirmed", and a later stage takes that request back. Every principle here exists to prevent that.

1. **A confirmation is a promise.** Answer "confirmed" only when the service did: the request will then be proven and settled exactly as it stands. Otherwise pass on the service's reason: rejected, with the code of the check that failed, or not now. The rules exist so that no answer ever has to change.
2. **The program decides what is valid.** The service finds out by running the program's own logic, the logic that is proven later. A second check written by hand will one day disagree with it.
3. **The order is set once.** Requests are proven in the order in which the service confirmed them, and nothing changes it later.
4. **Proofs are strict.** A batch in which one request fails is returned whole, with the open batch's requests after it. Nothing is skipped or partly applied, so every problem has to be caught when the request arrives.
5. **Sealing sets the pace.** Apogee proves only sealed batches: the service seals on the schedule the developer picks, one batch a day by default, and the backend may seal sooner, so when a request settles is the developer's choice. One batch is in flight at a time, and the next one fills behind it.
6. **Users can always leave.** A user can deposit, or send a forced exit, straight to the vault, without the backend. Settle each well within D, 14 days: one older than that lets anyone freeze the vault for good.
7. **Settle before a change.** Let every batch settle before the program changes, before the service's key changes, and before the project is deleted.
8. **Know what the backend is trusted for.** Which requests go in, in what order and when; its decisions within the limits users signed; and the judgment in every action it signs as ADMIN. It cannot debit a user without that user's signature. A guarantee users rely on belongs in the program's logic, where the proof enforces it.
9. **Limit what comes in.** Every request that is proven is paid for, from the fuel contract and Apogee's invoices, and user addresses cost nothing to make. Turn floods away before they reach the service ([abuse.md](abuse.md)).

**Seals have a pace.** A deployment seals on its schedule, at fixed times every 24, 12, 6, 2 or 1 hours, one batch a day by default, a time with nothing to seal skipped and costing nothing, and takes at most one seal an hour, its first at any time; each batch has one fixed cost to prove and settle on Ethereum, however few requests it holds, proving $0.60 of it in Production, Apogee's price, and Staging free ([the guide](../guide.md) §5). So the open batch fills between seals, which costs less for each request, and nothing waits on a seal: the backend keeps confirming requests ([rules.md](rules.md) rule 2).

The rules that carry these out are in [rules.md](rules.md). The words they use are [the guide](../guide.md)'s, §8.
