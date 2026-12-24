---
name: backend-rules
description: The four rules that keep a confirmation from being taken back, to confirm only through the Apogee service, seal and settle in time, handle returned batches and settle before a change; the service's answers; what the developer's operations must provide; and what can still take a confirmation back
---

# Backend rules

Four rules keep a confirmed request from being taken back. Each says what to do, why, and how to check it. The Apogee service runs the app's logic, records each request with Apogee and seals the open batch on the deployment's schedule or at the backend's instruction; the rules say how the backend uses it. The words are [the guide](../guide.md)'s, §8.

## The service's answers

To a user's request, `POST /confirm`, or an action the service signs as ADMIN, `POST /admin`, the service answers one of:
- `confirmed`, with its id, its seq, its batch and its position there: recorded with Apogee, in the open batch, before the answer. The same request sent again gets the same answer, marked `again`, after a restart too.
- `rejected`, with the code of the rule that failed, such as `insufficient_balance`: nothing is recorded, and the service forgets it ([patterns.md](patterns.md) §3).
- `full`, with its reason: the open batch has no room for it, so nothing is recorded, and the answer says when the open batch may be sealed, with `next_seal` where the hour holds that seal back, and on a schedule, that the service seals it on its own as soon as it may (rule 2).
- `standby`, with the reason: the service records nothing now, as it is starting or restoring, or Apogee refuses it the deployment, naming Apogee's code. Send it again later. Once Apogee refuses its key for good, `forbidden` as when a promotion moved the key to another deployment, or `retired` as when the deployment has ended, the service writes no more, and the reason names the file to start it with.
- `halted`, with the reason: the service stopped, in one of four cases ([patterns.md](patterns.md) §10).

A confirmed request then follows its batch, as `GET /status/<seq or id>` gives it, after a restart too: `sealed`; `proving`, once a machine of Prime Fleet's takes it; `executed` in Staging, or `proven` in Production; `rolling`, while its submission reaches Ethereum; and `settled`.

## 1. Confirm only through the service

- **Do.** Send each request to the service, and tell the user "confirmed" only once it answers `confirmed`. A rejection carries the code of the rule that failed: show it. Decide validity with no check of the backend's own.
- **Why.** The service runs the program's own logic, which every check and proof of the batch runs again, and records the request with Apogee before it answers. A check written another way, such as a balance comparison in SQL or a cached value, will one day disagree with it.
- **Check.** Send random and hostile requests. Every request the service confirms applies in its batch, and the backend confirms none the service did not.

## 2. Seal, and settle in time

- **Do.** Pick how often the deployment seals, in the console or with `set_sealing`: every 24, 12, 6, 2 or 1 hours, one batch a day unless changed; an agent's change that seals Production more often waits for the developer's confirmation on Home, as it raises the proving cost. The Apogee service then seals the open batch on its own at fixed times, those hours apart from the deployment's first batch's seal, if it holds a request or a deposit or forced exit of the vault's then, or sooner once it is full: a time with nothing to seal is skipped and costs nothing, and a request that comes after a time waits for the next. Seal sooner, `POST /seal`, when the business needs its requests settled sooner: at a count, or when a result must be final. One sealed batch is in flight at a time: until it settles, a seal is refused, `in_flight`, and the open batch keeps taking requests; and a deployment seals at most one batch an hour (below). When the service answers `full`, hold new requests, losing none, and send them again once the batch in flight has settled, `next_seal` has passed and the open batch is sealed. However rarely batches are sealed, one is sealed, and settles, within 14 days of any deposit or forced exit.
- **Why.** A seal is the instruction to prove: nothing is proven or settled without it. A deposit or forced exit left unsettled for 14 days lets anyone freeze the vault, for good, which takes back everything not yet settled.
- **Check.** Stall the batch in flight: the service answers `full`, the backend holds every request meanwhile, and the open batch is sealed once that batch settles and `next_seal` has passed, by the service on its schedule or by the backend. An alarm fires on the oldest unsettled deposit or forced exit well before 14 days.
- **The vault's records.** The service takes the deposits and forced exits waiting on the vault into the open batch itself, before its first request, up to 131 forced exits a batch, and seals a batch that holds only them on the schedule, as `POST /seal` may sooner: so a deployment with no requests still settles them. At one batch a day a deposit or forced exit waits about two days at most, est., about two of the schedule's intervals with its batch's proving and settling, the fixed times changing nothing in that; where more wait than a batch takes, forced exits filling its 131 withdrawals, the service marks the open batch full and seals it as soon as the hour allows, so a flood is served about 131 an hour, est., each batch at the developer's cost. A service built before the vault's records were taken never asks for them: the gateway then refuses the open batch's first request, 409 `records_waiting`, once a record has waited longer than the schedule, so rebuild the service from the current release. To check it, queue a deposit and a forced exit with no request sent: `GET /health` shows them in the open batch, `open.deposits` and `open.exits`, and the next seal settles them.
- **At most one seal an hour.** A deployment's first seal is never refused; a later one sooner than an hour after the seal before is refused, HTTP 429 `cadence`, with `retry_after`, the seconds left, `next_seal`, the time from which a seal is taken, and the header `Retry-After`. As with `in_flight`, the open batch keeps taking requests: keep sending them, and seal once `next_seal` has passed. Never promise a user settlement sooner than the deployment seals: on its schedule, one batch a day by default, or sooner as the backend seals, never more than one batch an hour. Count this hour in the 14 days, and in each drain before a change (rule 4). To check it, seal twice within an hour: the second is refused `cadence`, the requests sent meanwhile are confirmed, and the backend seals once `next_seal` has passed.
- **One fixed cost a batch.** Each batch's final proof, wrapped for Ethereum in Production, and its settlement there cost the same however few requests it holds, so a fuller batch costs less for each request. Proving one costs $0.60 in Production, Apogee's price, so up to $0.60 a day at one batch a day, the default, as a seal time with nothing to seal is skipped and costs nothing, plus $0.60 for each extra seal, at most one batch an hour: each `POST /seal` sooner than the schedule, and each batch sealed early because it is full or forced exits overflow it, is one; Staging is free ([the guide](../guide.md) §5). Let the schedule seal, and seal sooner only when the business needs its requests settled, not after each request.

- **An unpaid invoice stops every deployment of the project at its due date, Staging's included.** The webhook hears `invoice.due` 7 days before an unpaid invoice's due date, `stage` `reminder`, and at it, `overdue` ([patterns.md](patterns.md) §4): alert the operators on both, so a person pays it with the console's **Pay** button in time. At the due date, unpaid, every deployment of the project stops, Staging's included: Production's batches wait, unproven, and Staging's, unchecked, the service still taking requests, and 14 days after a vault's oldest deposit or forced exit waiting anyone may freeze that vault; paying resumes them.

## 3. Handle returned batches

- **Do.** The webhook handles `batch.returned` ([patterns.md](patterns.md) §7): it drops an event whose `id` it has handled; it finds the backend's requests among the returned batch's actions and the open batch's after it, by their signatures, or by `key` for those the service signed as ADMIN; and it sends again those the backend still wants, each judged again on the state then. It accepts the event's large body: about twice the open batch's limit in bytes, 16 MB or more.
- **Why.** A batch comes back whole, for one of three reasons, its `cause`: `invalid_action`, an action in it the app's program would not run; `capacity_exceeded`, the batch past its limit, three faults of the machines proving it, or a batch no Ethereum transaction can carry, its settlement needing more gas than one transaction may take, or out of gas twice, so seal smaller batches, with fewer withdrawals; and `submission_refused`, Ethereum refused its submission, with Ethereum's reason. None of its requests took effect, nor any of the open batch's after it. The service restores from the last settled state, and the next seal takes the batch's number again. A backend that does not handle it loses those requests, and its users' confirmations with them. Should a returned batch land on Ethereum after all, Apogee halts the deployment and sends `deployment.halted`, naming that batch ([patterns.md](patterns.md) §4): its requests took effect, and those of the batch sealed since in its number did not.
- **Check.** Deliver one returned batch twice, and one about twice the open batch's limit: the handler accepts both, and sends each request it still wants once.

## 4. Settle before a change

- **Do.** Before a new program goes live, before the service's key changes, and before a Production project with contracts is deleted, stop taking requests, seal, and let every batch settle, in the orders of [patterns.md](patterns.md) §11.
- **Why.** The Suite makes a program live only on a drained deployment: no service connected, the batch in flight settled and the open batch empty. A request signed under the old program and not yet applied is void after it, as each signature names the program it was made under. And the service's key must hold ADMIN when each batch starts, so a new key is granted ADMIN in a batch that settles before the service takes it.
- **Check.** In Staging, go live on a new Build and change the service's key, each with requests arriving: nothing confirmed is lost.

## What the developer's operations must provide

- **ADMIN keys kept apart:** the Apogee service's on the developer's server only, and a second holder's offline, to replace it. Stolen, or all lost, ADMIN keys end the deployment.
- **The service's secrets in files,** outside the repository, each named by a variable of its environment: its ADMIN key, the version's service key, and the token its `/seal` and `/admin` take, without which it does not start.
- **An Ethereum node of its own,** read at the finalized block, for the vault's queues and events ([patterns.md](patterns.md) §8).
- **Limits on what comes in,** at every layer ([abuse.md](abuse.md)).
- **Alarms** on the oldest unsettled deposit or forced exit against 14 days, on `full` that lasts, on a returned batch, on fuel and its spending, on how long a confirmation takes, and on a freeze, a cease, or an upgrade queued or canceled.

## What can still take a confirmation back

Under the four rules, a confirmed request is taken back only if one of these happens.

- **(a) Its batch is returned** (rule 3). Sent again, it applies unless the state no longer allows it.
- **(b) The vault freezes or ceases** before its batch settles.
- **(c) The logic's two runs disagree:** run natively, as the service runs it, and run as the program that is proven. That is a bug in the framework, the code every Apogee app shares. The service runs each request both ways, refusing one the second would not run, `guest_refuses`; a disagreement found at a seal stops the service.
- **(d) The developer's own operations fail:** ADMIN keys lost or stolen, or a deposit or forced exit left unsettled for 14 days.
- **(e) Ethereum reverts a finalized block.**

In Staging a reset is another, by design. Where the app acts on a result outside Apogee in a way that cannot be undone, it waits until the request's batch has settled.

How to write each part is in [patterns.md](patterns.md), and the known mistakes in [pitfalls.md](pitfalls.md).
