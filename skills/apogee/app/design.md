---
name: app-design
description: Turning what the developer wants into tables, roles and actions. How each part works, the rules every design follows, and a review list. Read before drafting or changing a project's definition.
---

# Designing an app

An app on Apogee is its structure: persistent tables, roles, and actions, each action with its signers and its logic. Apogee generates everything else from that structure. Start from the developer's words ([voice](../voice.md)), draft the whole structure, and show it to them.

## 1. From their words to a structure

| They describe | It becomes |
|---|---|
| A step a user or their team takes | An action, named as a verb in snake_case |
| Something the app remembers between steps | A table, named as a noun in PascalCase |
| A power some people have and users don't | A role, named in UPPER_SNAKE_CASE |
| Money that waits while something is under way | A table that holds funds |
| Something that opens or closes at a certain time | A status field, changed by an action the backend signs |
| A rule that must never break | A check in an action's logic |

Build lists every reason a project does not build, each with its place.

## 2. Tables

- **A table maps a key to a value,** like a database table with a primary key. The key and the value are fixed-width fields of these types: `bool`; unsigned integers `u8`, `u16`, `u32`, `u64` and `u128`; `U256` for amounts; `UserAddress`; `Owner`, a user address or an entity's (below), for whoever holds a balance; `L1Address`, an Ethereum address or token; `bytes32`; and enums.
- **A record fits one leaf.** The Tables page shows each table's byte budget, and where padding costs bytes. Split a record that does not fit.
- **Keys are how actions find records.** Logic reads a record by its exact key, and cannot search or list a table. The backend keeps its own indexes for search and lists, and passes keys in the actions' fields.
- **Absent is a state.** A key with no record reads as absent, and logic decides what that means.
- **Apogee's own tables** are in every project, and logic can read but not write them: the balances, the counters that make each signature apply once, and the roles' holders.
- **Once the app is live, its tables are permanent.** A later version may add tables after the last, but it never changes or removes one: each table's place, name, fields, whether it holds funds and its claims stay as they are, because the live records are read by them. Design each table's fields for the long term, and meet a later need with a new table keyed like the old one. An app has at most 61 tables of its own, beside Apogee's 3, so leave room in the first release for the tables later versions append.

## 3. Tables that hold funds, and their claims

- **A table holds funds** when its rows hold value for someone. Each row then owns an **entity**, an address with balances that only the app's logic can move.
- **Claims** say who receives an entity's value if the vault freezes or the deployment ceases: a field of the row naming the person, or a share field in a second table whose key starts with this table's key. Today that value comes back only through the app's own actions while it runs, so after a freeze or a cease it has no way out. **Not built yet:** the vault's exit for that value ([guide](../guide.md) §6). As designed for launch, it shares each table's value out by its claims, and only a vault created after it is built offers it. Without claims the value is stranded even then, and the launch checklist warns.
- **Remove such a row only once its entity is empty.**

## 4. Roles

- **ADMIN** is role 0, built in. Its holders sign every batch's statement and grant and revoke every role, through the built-in actions `grant_role` and `revoke_role`.
- **The app's roles** take ids from 1. A role's id never changes once declared, and once the app is live, no role is removed or renamed: a later version may only add roles, which start with no holders.
- **A role is a set of holders,** each a user address. The genesis holders are who holds each role when the deployment starts: at least one for ADMIN, and two advised, kept apart, so that either can replace the other's lost key. A person sets them on the Roles page. The contracts start from the holders Apogee records at the project's creation, a Staging reset or promotion, not from the Roles page as it is later: in Staging, until the contracts are deployed, the launch checklist warns of holders a reset has not recorded, and after promotion they are fixed ([the guide](../guide.md) §6).
- **A role among an action's signers** brings in a party the backend needs. It is no guard against a stolen ADMIN key, which can grant itself any role.

## 5. Actions and their signers

- **An action has fields,** fixed-width like a record's, and **an ordered list of one to eight signers,** each `user` (any user address) or a role's name (a holder of that role).
- **Every signer signs the same message:** the fields, every signer's address in order, and the first signer's counter. The signature holds for this action of this program of this deployment, once.
- **The logic may debit any signer,** since each signed.
- **The counter belongs to the first signer.** A newer request on the same lane, or the signer's own `revoke`, ends an older one not yet applied. A request that waits for other signers takes a lane of its own, so it blocks nothing else.
- **Keep signers few.** Each is a signature check, the largest fixed cost of a request ([app-logic](logic.md) §4).

## 6. Value that waits

- **A commitment escrows.** An action where a user puts value behind something that settles later moves that value into the row's entity in the same action. Later actions pay it out or refund it, or the owner cancels where the app allows, all in logic. The value never waits outside the proven state.
- **One signature a side.** A deal between two users is two actions: the first escrows, the second completes against the escrow, and neither waits for the other's signature.
- **Withdrawals** are an action the app declares, whose logic calls `s.balances.withdraw`. Without one, users leave only by forced exit, and the checklist warns.
- **App tokens** are minted and burned by name in logic, with no cap, and never leave Apogee. The public manifest lists every action that mints, burns or moves one.

## 7. Time, and what the backend decides

- **The app has no clock.** Something that opens or closes at a time has a status field. An action ADMIN signs changes it when the backend decides, and the other actions check it.
- **The backend decides; the logic checks.** The backend chooses which requests go together, in what order, and at what terms within the limits users signed. The logic proves those limits held. Let the backend search and choose, and let the logic verify: it is cheaper to prove, and it keeps the business's judgment where it belongs.
- **Actions ADMIN signs are trusted for their judgment.** The public manifest lists each action that ADMIN, or only roles, sign and that moves value.

## 8. Review list

- Every step is an action, signed by exactly who must approve it.
- Every value that waits is escrowed, in the action that commits it.
- Every table that holds funds has claims.
- Users can withdraw.
- Every key is how some action finds its record, and no action needs to search.
- Every rule users rely on is a check in the logic, not a promise of the backend.
- Records fit their budgets. Amounts are `U256`, and ids and counts are integers of their own width.
- Nothing in the logic depends on time.
