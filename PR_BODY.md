# Support the CLZ opcode (0x1e, EIP-7939)

## Motivation

`CLZ` (count leading zeros, `0x1e`) is introduced by [EIP-7939](https://eips.ethereum.org/EIPS/eip-7939) and ships in Fusaka. Symbolic execution of any contract that emits it currently aborts:

```
WARNING  Encountered HalmosException: Unsupported opcode 0x1e
```

This blocks projects already using it — e.g. OpenZeppelin's `Math.clz` / `Math.log2`, whose `testSymbolicCountLeadingZeroes` invariant test cannot run under halmos. Same class of gap as #129.

## What this does

Adds `CLZ` as a fully supported opcode:

- **Opcode tables** — `OP_CLZ = 0x1E` (`contract.py`), `EVM.CLZ` + `str_opcode` mnemonic (`utils.py`).
- **Dispatch** — one unary case in `sevm.py` (`state.push(state.popi().clz())`), alongside the other bit ops.
- **`HalmosBitVec.clz()`** (`bitvec.py`):
  - *Concrete* fast path: `size - value.bit_length()` (naturally gives `256` for `0`).
  - *Symbolic*: a divide-and-conquer encoding (`_clz`) — if the high half is all zeros, the result is `width/2 + clz(low half)`, else `clz(high half)`. Depth is `log2(width)` (8 levels for a 256-bit word), so the z3 expression stays small.

Per EIP-7939, `CLZ(0) == 256` and `CLZ(x) == 255 - floor(log2(x))` for a 256-bit word.

## Tests

- `tests/test_bitvec.py::test_clz_concrete` / `::test_clz_symbolic` — boundary values (0, 1, 0xFF, single-bit, all-ones); the symbolic test substitutes concrete `x` into the symbolic expression and checks it reduces to the expected count.
- `tests/test_sevm.py` — CLZ cases added to the parametrized opcode-dispatch test (symbolic + concrete).

All pass; no regressions in the existing bitvec/sevm opcode suites.

## Notes

- Encoding assumes a power-of-two width; all EVM stack words are 256-bit. The recursion is width-generic for future reuse.
- No gas-schedule change (halmos does not model precise gas); decoding needed no change since `CLZ` is a plain single-byte opcode.
