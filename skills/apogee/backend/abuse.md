---
name: backend-abuse
description: Protecting the backend from spam and floods. Why it matters more on Apogee, the limits to set at each layer, what the app's own design can do, and how to test it. Raise it when the intake route is written, when an action any user can sign is added, and before launch.
---

# Spam, floods and throttling

Any public backend needs limits. On Apogee they matter more, for five reasons. The words are [the guide](../guide.md)'s.

1. **The developer pays for every request that is proven.** Each batch's settlement is repaid from the deployment's fuel contract, and Apogee invoices Prime Fleet's proving. A flood of valid requests drains the fuel, and once it is short, proving waits for everyone.
2. **User addresses cost nothing to make.** Keys come from a recovery phrase, so anyone can make thousands of addresses. A limit per address alone is easy to get around.
3. **One service, one request at a time.** The Apogee service confirms one request at a time, so every request that reaches it makes every other user wait; and once a flood fills the open batch, every request is answered `full` until the batch in flight settles and the open batch is sealed.
4. **A rejected request still costs a run.** Checking a request means running the app's logic, even when the answer is no.
5. **Records stay.** A record an action creates stays in the state until logic removes it.

A deployment takes at most one seal an hour, so once a flood fills the open batch, every request may be answered `full` until the next seal the hour allows, which the service takes on its own: keep a flood well below the open batch's limit.

## Where to set limits

From the outside in. Each layer turns away what it can before the next, costlier one.

1. **At the edge:** a maximum request size, timeouts, and limits per IP address and per connection. A public app adds a CDN or firewall in front.
2. **Before the service:**
   - **Who is asking.** Tie requests to the app's own accounts or sessions, and set quotas per account as well as per user address.
   - **Cheap checks.** A request that is malformed, past a quota, or whose signatures do not verify is turned away before the service. The signing kit verifies a signature quickly, and it stops forged requests early.
   - **The same bytes again** get the first answer from the service, which runs nothing for them ([patterns.md](patterns.md) §3).
3. **In the service:** only the program decides (rule 1).
4. **The open batch.** Past its room, the answer is `full` (rule 2), and the backend holds, or turns away, what comes meanwhile.
5. **Fuel.** Watch the spending, and alarm on a spike before the account runs low.

## What the app's design can do

Make abuse cost the abuser, where the business allows:
- a minimum amount on an action that moves value;
- a fee in the app's logic, paid by the signer;
- a deposit escrowed with each record a user creates, returned when the record is removed;
- a cap on how many records one user may hold, checked in the logic;
- removing a record once its purpose is served.

Proven limits like these hold even against someone who gets past the backend's.

## The other doors

- **The webhook endpoint** checks each delivery's signature, drops duplicates by event id, answers fast, and takes a returned batch's large body.
- **The service** listens on the backend's own machine alone. Its secrets, its ADMIN key, the service key and its token, stay in files there, never in the frontend or the repository.
- **Routes that sign as ADMIN, or seal,** are separate from the public intake, behind the developer's own authentication, and never driven by a user's request alone.

## How to check

- Flood the intake route from many fresh user addresses and IP addresses. Confirmation for ordinary users stays fast, and the limits answer first.
- Send the same signed bytes many times. Each gets the first answer, and nothing applies twice.
- Drive spending up. The fuel alarm fires before the account runs low.

## When to raise it

Raise it without being asked: when the intake route is first written; when an action that any user can sign is added or changed, above all one that creates records; when the developer mentions a launch, a public beta or traffic; and before promotion.
