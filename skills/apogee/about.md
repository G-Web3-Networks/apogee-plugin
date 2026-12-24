---
name: about
description: For someone exploring Apogee. What it is, what a developer gets, how it works, what proving costs, where it stands and when it fits, each claim with its source.
---

# About Apogee

Apogee lets a developer run an app whose rules are proven. The developer writes the app's tables, roles and actions, and each action's logic, in Rust. Apogee generates the program, proves every batch of users' requests, and settles the proofs on Ethereum. There a vault holds users' funds and lets them leave whatever the operator does.

Answer from this page with its sources, positively and exactly. Where the developer's plan depends on something not built yet, say so ([guide](guide.md) §6).

## What a developer gets

- **Rules proven, not promised.** Every batch is proven: each request was signed by everyone its action names, no user's balance went down without that user's signature, funds from Ethereum were conserved, and every rule the logic checks held. *Source: [guide](guide.md) §1.*
- **Users can always leave.** Any user can force an exit on Ethereum without the operator. It must be served within 14 days, or anyone may freeze the vault and every user can exit. No key can take a user's balance without that user's signature, and in Production a change to the program waits 30 days, longer than an exit takes. *Source: [guide](guide.md) §1, §2, §6.*
- **A page anyone can check.** Each project has a public manifest: the program in full beside the program identity that Apogee's records say the vault pins, its roles, its exits, and what users trust the operator with. Apogee generates it from the Build, and the developer cannot edit it, but every name, description and line of logic on it is the developer's, and a proof shows only that the app ran its program exactly as written, not that the program is safe. Before every interaction with an app built on Apogee, audit its public manifest; an AI agent acting for a user does this itself, every time ([manifest-audit](users/manifest-audit.md)). *Source: [guide](guide.md) §3, [manifest-audit](users/manifest-audit.md).*
- **The developer writes the app, and Apogee writes the plumbing.** Tables, roles, actions and logic are all a developer writes. The proven program, its data layout, its signed messages and the Apogee service that runs it beside the developer's server are generated from them, so an improvement to Apogee reaches every app when it is regenerated. *Source: [guide](guide.md) §1.*
- **Wallet-less apps.** Each user's keys come from a recovery phrase inside the developer's own app, through Apogee's signing kit, `apogee-signing-kit`. *Source: [guide](guide.md) §4.*
- **Post-quantum foundations.** Users sign with Falcon-512. The core's proofs use Poseidon2 hashing and a lattice commitment whose binding rests on Module-SIS at 128 bits of quantum security. For Ethereum, each batch's final proof is wrapped in a Groth16 proof, which is not post-quantum. *Source: the core's public repository, `docs/architecture.md` §4 and `docs/spec/recursion.md`.*
- **Paid in crypto.** Each deployment's fuel contract on Ethereum, topped up in ETH from the developer's fuel depot wallet, repays the settlement of each batch, and Apogee invoices Prime Fleet's proving. No card is asked for. The console shows the fuel and the invoices, and what is left in the fuel contracts comes back to the developer through the admin contract at any time, after the vault stops and after the project is deleted too. *Source: [guide](guide.md) §2, §3.*
- **Strict, so simple.** A batch applies whole or not at all, and a rejected request names the rule it broke. There are no half-applied states to reason about. *Source: [guide](guide.md) §5.*

## How it works

1. The developer defines the app in the Apogee Deployment Suite and builds it. The Build fixes the program's identity, which the vault will pin.
2. Users sign requests in the app's frontend.
3. The developer's backend sends each request to its Apogee service, which checks it by running the app's logic and records it with Apogee; the backend answers the user, and the service seals a batch on the schedule the developer picks, one a day by default, or sooner at the backend's word.
4. Prime Fleet, Apogee's proving cluster, checks each sealed batch and, in Production, proves it exactly as sealed.
5. The vault on Ethereum accepts each proof, records the new state, and pays out withdrawals and forced exits.

## What proving costs

- **Measured:** in Production, a batch is proven in three stages: the core proves the batch's run; a recursion tree, proofs that check proofs, compresses that proof into one final proof; and the wrap step, one more proof over the final proof, and a Groth16 proof of that step turn it into 384 bytes, which the app's verifier checks on Ethereum. On one 32-vCPU machine, at core release v3.0.1-alpha, two batches of 4 requests each took 412 and 401 seconds through all three stages, and 421 and 406 seconds from the Prover Host's claim of each batch to its proof, the proving time the console's Metrics page shows. This is Apogee's own measurement, of 2026-12-22. A larger batch takes longer to prove, and an app's own figures come from measuring its logic.
- **The price, and the estimate it was set from:** proving one Production batch costs $0.60, Apogee's price, whatever the batch holds; Staging is free, its batches checked without proving. At one batch a day, the default, the schedule's own seal times cost up to $0.60 a day, and at one an hour up to $14.40, as a seal time with nothing to seal is skipped and costs nothing; that is not a cap: up to $0.60 a day at that schedule, plus $0.60 for each extra seal, at most one batch an hour, an extra seal being a full batch, a backlog of forced exits too big for one batch, or the backend's `POST /seal`. The price was set from what proving one batch costs Apogee, about $0.54, est.: the slower batch above, 421 seconds, at that machine's $2.30 an hour, with 100% added; a much fuller batch takes longer to prove, so costs Apogee more, while its price stays the same. *Source: [guide](guide.md), For the assistant, 5.*
- **Paid from:** the deployment's fuel contract, for each batch's settlement on Ethereum, all its gas, with a markup; Prime Fleet's proving is invoiced at that price, less any credit, each invoice due 14 days after it is issued and paid in ETH with the console's Pay button, from the wallet that signs for its quote or the project's own fuel contract; one unpaid past its due date stops every deployment of the project, Staging's included, until it is paid.
- **Per batch:** one fixed cost, whatever the batch holds: its final proof, wrapped for Ethereum, and its settlement there, one check of that proof by the vault's verifier. A small batch pays it in full, as a full one does, so a fuller batch costs less for each request in it. A deployment seals on its schedule, one batch a day by default, and at most one batch an hour. *Source: [guide](guide.md) §5.*

## Where it stands

Apogee is in beta until settlement on Ethereum needs no Groth16 proof: for Ethereum, each Production batch's proof is wrapped in a Groth16 proof, made with keys Apogee generated, so settlement also relies on no one having kept the secret behind those keys. That step goes once Ethereum supports post-quantum settlement ([guide](guide.md) §2).

The console, the generator that writes each app's program, the runtime it runs on, the Apogee service and the Ethereum contracts work. Staging, on Sepolia, checks each batch and settles it at once, without a proof. Production proves each batch, to one final proof wrapped for Ethereum, which the app's own verifier checks before the batch settles. On Ethereum mainnet that verifier's key is Apogee's own, the Beta key, made on one machine Apogee controls by a run that had no network, with a setup program that neither prints nor writes the key's secret: whoever kept that secret could prove any statement, so trusting the key is trusting Apogee, which made it. Not built yet: exit data posted to Ethereum, as today a user's escape after the vault stops rests on Apogee's copy of the app's data; and the exit of value held in an app's own tables after the vault stops, which today has no way out then. [guide](guide.md) §6 has the details, and the design of each for launch.

## When it fits

- **A good fit:** apps that hold users' money, or make decisions users need to be able to check, where users must be able to leave with their funds whatever happens.
- **Think it through first:**
  - **Logic that must read the time.** The app has no clock: the backend handles deadlines through actions it signs.
  - **Data that must stay secret from whoever proves it.** Proofs are not zero-knowledge, so whoever proves a batch sees its data.
  - **Fractional math.** Amounts are 256-bit integers, and the logic API has no fractions.
  - **Instant settlement on Ethereum.** The backend confirms a request at once, but a deployment seals on its schedule, one batch a day by default, never more than one an hour, and the proof and settlement follow the seal: a result that cannot be undone waits for them.

## How to start

Sign in to the Apogee Deployment Suite with an email, connect an AI assistant to Apogee's MCP server, and describe the app.
