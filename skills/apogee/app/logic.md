---
name: app-logic
description: Writing an action's logic. The logic API, what Build refuses, failure codes, what makes a request cost more or less to prove, and how to measure it. Read before writing, reviewing or speeding up logic.
---

# Writing logic

Each action's logic is one Rust function, in its own file under `actions/` on the Logic page. The same code runs in the Apogee service, which confirms each request by running it, again when Prime Fleet checks the batch, and in Production inside the proof. So a rule that fails, fails in the service, and the request is rejected before anything is recorded.

## 1. The shape

```rust
pub fn <action>(s: &mut State<'_>, a: &Signed<F>)
```

- **`a` is the request.** Its fields read directly, `a.<field>`, or all at once, `a.fields()`. Its signers are `a.signer(i)`, in declared order, each a payer. Its counter is `a.nonce()`.
- **`s` is the state:** the tables to read and write, the roles to check, and the balances to move.
- **The authority** is `app/logic.rs` on the Logic page, the logic API's reference, and `generated/schema.rs`, the names generated from the project's tables, roles and actions. Use only what they list, and never invent a call. `get_logic_reference` answers both as text, with `generated/lib.rs`, or every reason the project does not generate: read it before writing logic.

## 2. The calls

| Call | Does |
|---|---|
| `s.get::<T>(&key)` | The record at `key` of table `T`, or `None` |
| `s.must::<T>(&key)` | The record, or fail with `no_record` |
| `s.put::<T>(&key, &value)` | Create or replace a record of one of the app's tables |
| `s.remove::<T>(&key)` | Remove a record, or fail with `no_record` |
| `s.holds(&address, ROLE)` | Whether an address holds a role; `ADMIN` is 0, and each app role has a constant of its name |
| `s.entity::<T>(&key)`, `entity::<T>(&key)` | A funds-holding row's entity, as a payer, and its address |
| `s.balances.of(&owner, &token)` | A balance, of a user or an entity |
| `s.balances.transfer(&payer, &to, &token, amount)` | Debit a payer and credit `to`; past the balance, fail with `insufficient_balance` |
| `s.balances.withdraw(&payer, &token, &l1_to, amount)` | Send a token from Ethereum back to an Ethereum address; an app token fails with `app_token_never_leaves` |
| `s.balances.mint(&name, &to, amount)`, `s.balances.burn(&payer, &name, amount)` | Create or destroy an app token, by its name |
| `a.signer(i).address()` | Signer `i`'s address |
| `U256` arithmetic | `+ - * / %` fail past the range or on division by zero; `checked_add`, `checked_sub` and `checked_mul` give `None` instead |
| `assert!(cond, "code")`, `panic!("code")`, `.expect("code")` | Fail with a code |

## 3. The rules

- **Failing is how logic says no.** Fail with a snake_case code that names the rule: `assert!(<the rule holds>, "<rule_name>")`, as the runtime's own `insufficient_balance` and `no_record` do. The Apogee service rejects the request with that code, which the backend shows the user.
- **Every amount is a `U256`.** Ids, counts and rates keep integers of their own width.
- **Only payers are debited:** a signer of this request, or an entity of the app. Logic cannot make a payer, and one carried into another request fails.
- **Logic writes only the app's tables.** Apogee's tables change only through `s.balances` and the built-in actions.
- **The containers are `Vec` and `BTreeMap`,** which the logic API provides.
- **Build refuses** a logic file that is not one public function of the shape above, with private helpers at most, or that reaches past the logic API and the schema, such as `std`, `unsafe` or an attribute. It then compiles. A compile that fails gives the compiler's own messages as the Build's reason, which `get_project` answers: every error in order, each with its place, and the compiler's summary, within 16,000 characters, its warnings left out first, saying how many lines it left out.

## 4. What a request costs to prove

The proof covers every instruction the logic runs, so cost follows the work. For one request, the heaviest first:

1. **Its signers.** Each is one signature check, the largest fixed cost of a request.
2. **The records its batch touches.** Each distinct record a batch reads or writes is opened from its table once, and written back once if it changed, for the whole batch. A record that many requests in a batch share is paid for once; a request that touches many distinct records pays for each.
3. **Its arithmetic.** Adding and comparing amounts is cheap. Dividing a `U256` costs the most, more still when the numbers are very large, so divide where the result needs it and nowhere else.
4. **Its loops and allocations.** Every iteration is proven. Memory is never freed during a batch, so allocate outside loops and size collections up front.

And the backend's levers, for a whole batch:
- **Fuller batches** spread each batch's fixed costs: the signature check on the batch's statement, opening and writing back each table it touches, and in Production its final proof, wrapped for Ethereum, which the vault's verifier checks once as it settles, the same for a batch of one request as for a full one. A deployment seals on its schedule, one batch a day by default, never more than one an hour, so let requests gather in the open batch between seals ([guide](../guide.md) §5).
- **Proving is paid in whole blocks of work,** so a batch that barely starts a block pays for all of it.

## 5. Patterns that prove cheaper

- **Choose outside, check inside.** Let the backend search, match and compute, and pass the result in the action's fields. The logic checks that it is valid. Checking an answer costs less than finding it.
- **Look up by key.** Design keys so that each action reads exactly the records it needs ([app-design](design.md) §2).
- **Read once, write once.** Read a record into a variable, change the variable, and put it once.

## 6. Measuring

The Apogee service measures each request as it confirms it, and rejects one too large for any batch, `too_many_cycles` or `too_large`. `GET /health` gives the open batch's cycles, `batch.settled` each batch's cycles and shards, and in Production the Metrics page shows them over time.
