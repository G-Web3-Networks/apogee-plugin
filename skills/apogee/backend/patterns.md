---
name: backend-patterns
description: How to write each part of an Apogee backend so that the rules hold. The intake route, the actions the backend signs as ADMIN or forwards from the console, the webhook, sealing, a returned batch, watching Ethereum, a stopped vault, restarts, a change of key or of program, and the frontend
---

# Backend patterns

How to write each part so that [the rules](rules.md) hold. Every call below is to the Apogee service, which listens on the backend's own machine alone; [the guide](../guide.md) §8 defines the words. Apogee's CLI is to run it beside the server, `npx @gweb3/apogee dev -- <the server's command>`, which gives the server `APOGEE_SERVICE_URL` and `APOGEE_ADMIN_TOKEN_FILE` and starts the service again on a new program; the CLI is not published yet, so a developer cannot run it yet ([the guide](../guide.md) §6).

## 1. The intake route

1. Authenticate, and apply the app's own policy: rate limits and quotas ([abuse.md](abuse.md)), business checks.
2. Send the signed request to the service's `POST /confirm` (rule 1). It runs the logic, and records the request with Apogee before it answers.
3. Write the app's own records from the answer.
4. Reply with the service's answer.

```js
app.post('/requests', async (req, res) => {
  await policy(req.session, req.body);                     // the app's own checks
  const r = await fetch(`${SERVICE}/confirm`, {            // rule 1: the program's logic decides
    method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify(req.body) });
  const answer = await r.json();                           // confirmed, rejected, full, standby or halted
  if (answer.status === 'confirmed') await record(answer); // search indexes, histories, views
  res.status(r.status).json(answer);
});
```

The request is a unit as Apogee's signing kit writes it, each value in its one JSON form, the one the service writes back; the service refuses any other form.

## 2. An action the backend signs as ADMIN

`POST /admin`, with the service's token, `{ action, fields, lane?, key? }`: the service signs it with its ADMIN key, at the next seq of its lane, and confirms it like any request. Only an action ADMIN alone signs goes this way; one that names other signers is signed by each, in the frontend or the admin console (§13). An action signed once applies once, but signing again makes another, so give each job a `key`, a unique id it picks: the same `key` again gets the first answer, and a retry never signs twice.

## 3. The same request twice

A request is known by its id, a hash of its deployment and the message its signers sign, which the signing kit's `requestId` gives before it is sent (§12). Sent again once confirmed, it gets its first answer, marked `again`, after a restart too: it applies once. A rejected request is forgotten, as on Ethereum: sent again, it is judged again, on the state then, so one the state refused may pass later. It stays usable until its signer's next request in the same lane applies, or a `revoke`: a user who wants it dead sends either. So a frontend that hears nothing sends the same bytes again, and signs anew only for a new intent.

## 4. The app's own records, and the webhook

Whatever else the app keeps, such as search indexes, histories and views, is written from the service's answers, so it matches what was confirmed. The project's one webhook endpoint, set on the Prover Host page, hears six events: `batch.settled`, on which the backend marks that batch's requests settled; `batch.returned` (§7); `deployment.halted`, on which the backend alerts its operators, who contact Apogee: Apogee halted the deployment, as the vault on Ethereum, at its finalized block, was not in the state a batch starts from, or held, at a batch's number, a different batch from the one Apogee recorded, and nothing more of it is proven or settled until Apogee's staff lift the halt, the service meanwhile answering every request `standby`; where the event names a batch returned before, `returned`, that batch's requests took effect on Ethereum after all; and nothing settles the vault's deposits and forced exits while it is halted, so 14 days after the oldest was queued anyone may freeze the vault, at the moment the event gives, `halt.freeze_from`: alert at once, as the app's public manifest shows the halt to everyone, with that moment; `action.signed` (§13); `contracts.changed`, every admin action on the live deployment's contracts on Ethereum, such as an upgrade queued, deposits paused, the vault stopped, fuel withdrawn, a submitter named, an owner changed, or a handover of the admin contract's ownership started or canceled, with `change`, what changed, before and after, its block, its transaction, `console`, true where it was made through the console and false where not, and `red`, for a queued upgrade its leave-by moment and the vault's build, `vault_build`, for a canceled handover `by_recovery`, true where the recovery address canceled it and false where the owner did, and for a fuel withdrawal `pays`, the invoice of Apogee's it paid where that was known as it was recorded, else null: paying an invoice from the fuel contract is the console's own action, `console` true, and never red. One made through the console arrives once the console sees it on Ethereum; one made outside it, once Apogee's check of the contracts finds it, about every 6 hours. Once the project is deleted, Apogee's check keeps watching its Production contracts while the developer's ETH in them, in the fuel contracts and the forced-exit fees the vault holds, is worth $1 or more, but a deleted project has no webhook: those changes show on its public manifest alone, which keeps answering by the vault's address. Each admin action is one event, whichever of the two finds it first: check that it was the developer's own, and if not, act at once. A handover of the ownership that the developer did not start may mean a stolen owner key, and the steps depend on the admin contract ([the guide](../guide.md), For the assistant, rule 11): with a recovery address, cancel it from there and recover the ownership to a fresh key, within the waiting period, 7 days in Production; with none, start no handover, but withdraw the fuel, cease the vault and start a new deployment, the same steps as when a handover the recovery address started was not the team's, which means the recovery key is stolen. The app's public manifest shows each to everyone, marked made through the console or outside it, but a fuel withdrawal that pays one of Apogee's invoices; and `invoice.due`, an invoice of Apogee's due in 7 days, `stage` `reminder`, or unpaid at its due date, `overdue`, with its id, its charge in US cents, less any credit from an earlier overpayment or a second payment of an invoice paid already, `usd_cents`, and in wei, `shortfall_wei`, its due date, `due`, and in words with its time zone, `due_words`, and what happens, `words`: at the due date, unpaid, every deployment of the project stops, Staging's included, its batches waiting, and anyone may freeze a vault 14 days after its oldest waiting deposit or forced exit; paying resumes them. On both, alert the operators, so a person pays it with the console's **Pay** button in time; the service goes on taking requests meanwhile. Each delivery arrives at least once, in any order: check its `Apogee-Signature` against the endpoint's secret and drop what fails, drop an event whose `id` was handled, order by batch number, not arrival, and answer 2xx at once. A reply cannot change a batch.

## 5. Reads

Serve rows and balances from the service's confirmed state, `GET /rows/<table>?<its key's fields>`, so a user sees a confirmed request at once. A deposit counts in its user's balance from when the service takes it into a batch, after Ethereum has finalized it: within about 12 seconds while the open batch holds no request, else once the next batch opens. `GET /status/<seq or id>` gives a request's state, after a restart too, `GET /health` the batch up to which every batch has settled, and `GET /program` each action's fields and signing context, which the backend passes on to the frontend.

## 6. Sealing

- **When.** The service seals on the deployment's schedule, set in the console, at fixed times those hours apart, counted from the deployment's first batch's seal, if the open batch holds anything then: a time with nothing to seal is skipped, and costs nothing, and a request that comes after a time waits for the next. It seals sooner once the open batch is full, as also where more of the vault's forced exits wait than a batch takes (rule 2). `GET /health` gives it, `seal_every`, the hours between seal times, and `seal_due`, the next time it seals the open batch if anything is waiting by then: while the open batch holds something, its seal time, null once that has come; while it is empty, the next of the times; null before the first seal, as the first batch is sealed as soon as it holds anything. Seal sooner as rule 2 says, watching deposits and forced exits (§8), not from a timer of your own, which only repeats the schedule. `POST /seal` takes the service's token.
- **Its answers.** `sealed`, with the batch's number; `empty`, with nothing to seal; `in_flight`, the batch before has not settled: seal again once it has, as `batch.settled` or `GET /health` says; `cadence`, a 429, sooner than one seal an hour allows (below); `returned`, the open batch was past a limit at its seal, or a batch before it came back, and the service restores (§7); `vault_stopped` (§9); `blacklisted`, as Apogee's staff have blacklisted the app: until they lift it, the service answers every request `standby` with that reason, and it goes on by itself once they have; and `halted`, as Apogee halted the deployment (§4, `deployment.halted`), the same until its staff lift the halt.
- **`full`.** Keep the requests answered `full`, in order, tell their users to wait, and send them again once the next seal is taken. Its reason says when the open batch may be sealed: once the batch in flight settles, and from `next_seal` on, which it carries where the hour holds that seal back; on a schedule, the service seals it on its own as soon as it may.
- **At most one an hour.** Every seal but a deployment's first waits an hour after the seal before: sooner, it answers 429 `cadence`, with `retry_after`, the seconds left, `next_seal`, the time from which a seal is taken, and the header `Retry-After`; `GET /health` gives `next_seal` too, as Apogee last answered it. Seal again once it has passed, from a timer, not a loop. Meanwhile the service keeps confirming requests into the open batch, so only their settlement waits. The seal before a change (§11) waits for `next_seal` too.

## 7. A returned batch

The handler of `batch.returned` (rule 3):
1. Check the signature; drop an event whose `id` it has handled.
2. Read its `reason`: the `cause` and a message saying what to do.
3. Find the backend's requests among `actions`, the returned batch's, and `open`, the open batch's after it: each carries its signatures, `approvals`, and, where the service signed it as ADMIN, its `key`. Both list requests alone, each at its position: the vault's deposits and forced exits they held go to the next batch by themselves.
4. Answer 2xx, and from a job of its own send again, in their order, those the backend still wants; tell the users of the others.

Its route takes a large body, about twice the open batch's limit in bytes, 16 MB or more. Meanwhile the service restores from the last settled state, answering 503 `standby`: send again once it confirms. The returned requests' seqs answer 404 and are taken again by later requests, so the backend forgets the seqs it kept for them and reads `GET /feed` again: it lists every request the service now holds since the last settled batch. A returned request keeps its id, which answers 404 until it is sent again.

## 8. Watching Ethereum

Read the vault through the backend's own node, at the finalized block: its deposit and forced-exit queues, a freeze, a cease, and an upgrade queued or canceled. Track the oldest deposit or forced exit not yet settled against 14 days (rule 2). A queued upgrade names the new program and the earliest time it may go live: plan its go-live (§11).

## 9. A stopped vault

Once the vault is frozen or ceased, Apogee takes nothing more of the deployment: the seal that finds it answers `vault_stopped`, and from then on the service answers every request with that reason. Requests recorded after the stop never take effect. Tell users to exit through the vault: a deposit the stopped state does not include can be refunded to who paid it, once, by the vault's `refund`, which anyone may send, a withdrawal settled before the stop stays a claim, which the vault's `claim` pays in any state, and each balance escapes at the last settled state ([the guide](../guide.md) §1). The app's public manifest then shows users the escape link, by the vault's address, `GET /api/v1/vaults/<vault>/escape?chain=<chain id>&address=<user address>&token=<token>`, with its steps: point users there, and have the app's frontend sign each user's exit request, as for a forced exit. The ETH left in the deployment's fuel contracts stays the developer's: a person withdraws it on the Fuel page, in any state of the vault, and once the project is deleted, with Recover fuel on its card on the projects page, or by hand through the admin contract ([the guide](../guide.md) §2).

## 10. Restart and recovery

- **The service keeps nothing a restart trusts.** At each start it restores from Apogee, the last settled state and every batch since, answering `standby` meanwhile. A request it confirmed is never lost by a restart, and its status, and its answer when sent again, stay as they were.
- **One service writes a deployment at a time.** Another stands by while one holds it, and takes over once that one has gone silent, as a service restarted after a crash does. A service whose place was taken stands by, answering every request with the reason. One whose key Apogee refuses for good, as after a promotion moved it to another deployment, writes no more: its reason names the file to start it with.
- **Halted.** The service stops in four cases, each found at a start: its deployment file's vault or chain is not Apogee's; the state it rebuilt does not match; a batch it replayed does not reproduce what Apogee recorded; or its key holds no ADMIN at the open batch's start. It stays up, answering every request with the reason: fix the cause, then restart it.
- **The backend's own database lost.** Rebuild its records from the service: the confirmed state by `GET /rows`, and the requests since the last settled batch by `GET /feed`.

## 11. A change of key or of program, and deletion

**The service's key.** The service refuses a request that would take ADMIN from its own key, `revokes_service_admin`. To change it:
1. Have the service sign `grant_role` of ADMIN to the new key, through `POST /admin`.
2. Seal that batch, and let it settle.
3. Restart the service with the new key.
4. Have it revoke the old key's ADMIN, through `POST /admin`.

**A new program going live,** a Build in Staging, or a version in Production once T has passed:
1. Stop taking requests: hold them, as for `full`.
2. Seal the open batch, and let every batch settle.
3. Stop the service.
4. A person goes live on the Contracts page. The Suite refuses while a service is connected, a batch has not settled or the open batch holds a request; from its check until the go-live is finished, or canceled, which it can be only until its activation is in a block, Apogee refuses every service the deployment.
5. Start the service of the new program. In Production it takes the version's key, which moved to Production at the go-live and replaced the previous version's, which no longer works. Before launch, a Staging go-live keeps the Initial Release's key. A service of the old program exits, naming the new one.

Requests signed under the old program and not yet applied are void: the frontend reads `GET /program` again, signs under the new program, and asks its users to sign again what did not apply.

**Deleting a Production project with contracts,** on Settings: **Close**, step by step: pause deposits, seal the open batch, let every batch settle, stop the service, then cease the vault; or **Cease now**, at the last settled state. Tell users first, and ask them to withdraw. The Delete dialog shows the fuel left, to withdraw before Delete; what stays can still be withdrawn from the deleted project's card on the projects page.

## 12. The frontend

- **Keys stay in the frontend.** Users' keys come from their recovery phrase, through Apogee's signing kit, `apogee-signing-kit`, which signs there. Neither the phrase nor a secret key ever reaches the backend.
- **A status for each request,** from `GET /status/<id>`, its id from the signing kit's `requestId`, and the webhook: confirmed, sealed, proven or executed, settled; or returned.
- **Nothing of value is shown before `confirmed`.** No optimistic balance.
- **A result that cannot be undone waits** until its batch has settled.

## 13. An action signed in the console

When every signer of an action has signed it in the Suite's admin console, the Suite sends the webhook `action.signed`, carrying the signed request. Forward it:

1. Check `Apogee-Signature`; drop what fails.
2. Drop an event whose `id` was handled.
3. Post its `request` to the service's `POST /confirm`, as the intake route does (§1).
4. Reply 2xx with the service's answer, which the console shows. Reply otherwise only when the service was out of reach or answered 503, so the Suite delivers it again.
