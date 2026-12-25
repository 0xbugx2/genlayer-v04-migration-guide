# Migrating an Intelligent Contract to GenVM v0.4: Why Your Bradbury Deployment Ends in FinishedWithError

*By Shu (@0xBugx2), builder of RubricOracle and SemanticTally. Written from a real migration on 2026-12-19, with transaction hashes you can verify.*

## The symptom

You deploy a Python Intelligent Contract to the Bradbury testnet. The transaction is accepted. Then execution finishes with `FinishedWithError`, `gen_getContractCode` returns nothing at the recipient address, and there is no stderr anywhere: the trace interface is not enabled on the public RPC, so you get a silent failure with no stack trace.

This happened to me twice in one night, with two different contracts:

- RubricOracle deploy tx `0x8105e2c9a87fdc143c883e35964c3c19a45383d94f98bc188ec587bf9f1d2377` — `FinishedWithError`, no code at the recipient.
- SemanticTally deploy tx `0x9b91aecfcc27f717d2fe81a5ea670f2041b31878238618efe06f472857851f1a` — same result.

My first hypotheses were all wrong: I raised `executionBudgetPerRound` to 0.01 GEN, renamed the contract class to `Contract`, and suspected the network. None of it mattered. A minimal contract with the same file header failed identically, which ruled out my contract logic entirely.

## The root cause

Bradbury (and Clarke) run **GenVM v0.4**. My contracts were written against the older v0.2-era SDK, pinned in the `Depends` header at the top of the file:

```python
# { "Depends": "py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6" }

from genlayer import *
```

A v0.4 runner cannot execute a contract pinned to the old SDK. The failure happens before your code runs, which is exactly why it looks like a network or budget problem: there is no error message from your contract because your contract never started.

The tell is the minimal-contract test. If a ten-line contract with the same header fails the same way, stop debugging your logic and check the SDK version your header pins.

## The migration

The good news: the migration is mechanical. My two contracts needed exactly six kinds of change, and not a single line of business logic moved.

### 1. Version line and Depends header

```python
# v0.4.0
# { "Depends": "py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0" }
```

The `# v0.4.0` first line is new. The `Depends` hash points at the v0.4 SDK.

### 2. Imports

```python
# before
from genlayer import *

# after
import genlayer as gl
from genlayer.types import *
```

The old star import mixed types and runtime objects together. In v0.4, types come from `genlayer.types` and everything else is namespaced under `gl`.

### 3. Contract base class

```python
# before
class RubricOracle(gl.Contract):

# after
class RubricOracle(gl.contract.Contract):
```

### 4. Storage types

```python
# before
rubrics: TreeMap[u256, Rubric]
evaluations: TreeMap[u256, Evaluation]

# after
rubrics: gl.storage.TreeMap[u256, Rubric]
evaluations: gl.storage.TreeMap[u256, Evaluation]
```

### 5. Storage decorator

```python
# before
@allow_storage
@dataclass
class Rubric:
    ...

# after
@gl.storage.allow
@dataclass
class Rubric:
    ...
```

### 6. Non-deterministic execution

```python
# before
result = gl.vm.run_nondet_unsafe(run_evaluation, validator_fn)

# after
result = gl.vm.run_nondet(run_evaluation, validator_fn)
```

Note the rename: `run_nondet_unsafe` is gone. If your code still calls it, you are on the old SDK whether your header says so or not.

Everything else — `gl.vm.UserError`, `gl.nondet.web.render`, `gl.public.write`, `gl.message.sender_address`, dataclasses, JSON handling — carried over unchanged in my contracts.

## Verification

I validated in three steps, cheapest first:

1. **Minimal contract on Clarke** (RPC `https://rpc.clarke.genlayer.com`, chain 4221, shared balance with Bradbury): deployed at `0x32e5d29dC7412361f3129A75FFF9E4A4838eE921`, tx `0xb75b8809856494a1888c6dd14b9a221f09528d15e23c0ed1f9d929e72c2f7a4a`, status `FINISHED_WITH_RETURN`, code retrievable via `gen_getContractCode`. This isolated the header as the only variable.
2. **Both real contracts on Clarke**: RubricOracle `0xb589e4364E9e3697eF7e452B07a6090B0ABA92e5`, SemanticTally `0x9816C516627A8390B2453284922ea0B762EA8DB1`, both `ACCEPTED / FINISHED_WITH_RETURN`.
3. **Both contracts on Bradbury** (RPC `https://rpc.bradbury.genlayer.com`) with the identical migrated files:
   - RubricOracle `0x5aA9fa512e64E9FcbE426b577A8435a128f51983`, tx `0xba698942033d4da4d4cb08bed0305e9924bf1f7726fd319c194a21f1cb35e453`
   - SemanticTally `0x48fb27a25Da5f4Bf2dca5E5C85Ad8F11dc78d6ea`, tx `0xa6db4b2b37b9dbc0a7b7ac3905e94ec0ac5477e84ea68eb1fb25bfd8b7d402d4`

   Both `FINISHED_WITH_RETURN`, and `gen_getContractCode` (parameter format `[{address}]`) returned the deployed code — base64 lengths 33,252 and 28,008 respectively. Total cost of the two Bradbury deployments: about 0.080 test GEN.

One deployment detail worth knowing: the official CLI (`genlayer` 0.40.5) hung indefinitely at "Setting up the deployment environment..." in my environment, including for the minimal contract. I deployed with my own `genlayer-js` script (`estimateTransactionFees` + `deployContract`) instead. If the CLI hangs for you, that is a tooling issue, not a contract issue — switch tools before you switch code.

## Checklist for other builders

Before deploying to Bradbury or Clarke:

- [ ] First line is `# v0.4.0`.
- [ ] `Depends` header pins the v0.4 SDK (`py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0`), not the old `1jb45...` hash.
- [ ] Imports are `import genlayer as gl` + `from genlayer.types import *`; no `from genlayer import *`.
- [ ] Base class is `gl.contract.Contract`.
- [ ] Storage fields use `gl.storage.TreeMap`; dataclasses use `@gl.storage.allow`.
- [ ] No `run_nondet_unsafe` anywhere; it is `gl.vm.run_nondet` now.
- [ ] Deploy a minimal contract first. If it ends in `FinishedWithError` with no code, the header/SDK version is wrong — do not touch budgets, class names, or logic.
- [ ] After deploying, verify with `gen_getContractCode` and check for `FINISHED_WITH_RETURN`, not just transaction acceptance. An accepted transaction with `FinishedWithError` leaves a recipient address that looks like a contract but holds no code. Never submit such an address anywhere as proof of deployment.
- [ ] Keep the failed transaction hashes. They are the fastest way to show a reviewer (or yourself, a week later) that the failure was environmental, not logical.

## Source

- RubricOracle: https://github.com/0xbugx2/rubric-oracle
- SemanticTally: https://github.com/0xbugx2/semantic-tally

The lesson I took from that night: on a fast-moving testnet, the version pin at the top of your file is part of your contract. When deployment fails silently, diff the header before you diff the logic.
