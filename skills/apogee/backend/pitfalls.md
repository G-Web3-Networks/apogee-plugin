---
name: backend-pitfalls
description: Known mistakes in an Apogee backend, what each one causes and the rule it breaks. For reviewing code and diagnosing failures
---

# Backend pitfalls

Each mistake below ends the same way: a user was told "confirmed" and the request is taken back or lost, or funds are stuck until users exit. The rule numbers are those of [rules.md](rules.md), the patterns those of [patterns.md](patterns.md), and the words are defined there and in [the guide](../guide.md) §8.

## Confirming

| Mistake | What happens | Rule |
|---|---|---|
| Checking a request with the backend's own code, such as a balance comparison in SQL or a cached balance, instead of the service | One day the two disagree, and the backend promises what the service rejects | 1 |
| Telling the user "confirmed" before the service answered `confirmed` | A request answered `full`, `standby` or `halted` was never recorded, and is lost | 1 |
| A job that sends its ADMIN action again without its `key` when it retries | The service signs another action, and it applies twice | pattern 2 |
| Signing a new request when a reply was lost | Two actions apply instead of one | pattern 3 |
| Treating a rejected request as dead | It stays usable, and passes once the state allows it, until its signer's next request in its lane applies or it is revoked | pattern 3 |
| Updating the app's own records from webhooks | They drift from what was confirmed, and a user reads an old balance after a confirmation | pattern 4 |
| Showing a balance before `confirmed` | The screen shows a result and then takes it back | pattern 12 |

## Sealing and returned batches

| Mistake | What happens | Rule |
|---|---|---|
| Sealing rarely, with a deposit or forced exit waiting | Once it has waited 14 days unsettled, anyone may freeze the vault, for good | 2 |
| Dropping the requests answered `full` | Users' requests are lost, though nothing failed | 2 |
| No handler for `batch.returned`, or a body limit too small for it | The returned requests are never sent again, and their users' confirmations are lost | 3 |
| Sealing again and again after `halted`, or no alert on `deployment.halted` | Nothing more is proven or settled until Apogee's staff lift the halt, so users wait unseen: alert the operators, who contact Apogee | pattern 4 |
| Keeping the seqs of a returned batch's requests, not their ids | Later requests take those seqs, so a stored seq names another request | pattern 7 |
| Sealing again at once, in a loop, after `cadence` | Every seal before `next_seal` is refused, and the loop only adds load | pattern 6 |
| Treating a seal answered `cadence` as a failure: holding or turning away users' requests while the seal waits for the hour | Users wait, or their requests are lost, though the open batch would have confirmed them | 2 |
| Sealing after every request | Each batch pays the whole fixed cost of its proof and settlement for one request, and seals past the first in an hour are refused `cadence` | 2 |
| A timer of the backend's own that seals on a fixed interval | The service already seals on the deployment's schedule, so the timer's seals are answered `in_flight` or `cadence`; pick the schedule in the console instead | pattern 6 |

## Operations

| Mistake | What happens | Rule |
|---|---|---|
| Revoking the old key's ADMIN before the new key's grant has settled | The service refuses it, `revokes_service_admin`; a service started on a key that holds no ADMIN halts | pattern 11 |
| No alert on `invoice.due`, so nobody pays the invoice by its due date | At the due date every deployment of the project stops, Staging's included: its batches wait, and 14 days after a vault's oldest waiting deposit or forced exit anyone may freeze that vault, for good; paying resumes them | 2 |
| Going live with the service running, or with a batch not yet settled | The Suite refuses the go-live until the deployment is drained | 4 |
| Starting the service with the previous version's key after a go-live in Production | Apogee no longer accepts that key: the version's own replaced it | pattern 11 |
| All ADMIN keys kept in one place | Losing them, or having them stolen, ends the deployment | operations |
| A secret of the service in the repository, in `.env` or in the frontend | Whoever reads it can sign as the service's ADMIN key, write the deployment or seal | operations |
| Acting on `confirmed` for a result that cannot be undone | One of the events at the end of rules.md takes the request back after the app has acted on it outside Apogee | operations |

## Abuse

| Mistake | What happens | Where |
|---|---|---|
| No limits on the intake route | A flood of valid requests drains the fuel contract, fills the open batch and makes every user wait | abuse |
| Limiting by user address alone | Addresses cost nothing to make, so the limit is easily dodged | abuse |
| An action any user can sign that creates records with nothing at stake | The state grows without bound, and every record stays until logic removes it | abuse |
| A route that passes users' input to the service's `/admin` or `/seal` | Anyone can have the backend's ADMIN key sign, or seal at will | abuse |
| A recovery phrase or a secret key sent to the backend | The backend now holds users' keys: one breach exposes them all | pattern 12 |
| A webhook endpoint that skips the signature check | Anyone can post fake events, and the backend acts on them | abuse |
