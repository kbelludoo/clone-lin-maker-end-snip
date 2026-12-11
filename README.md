# clone-lin-maker-end-snip

Experimental **LIN** clone of MakerDAO `End` global-settlement math
(`snip` art = tab/rate / `skip` bid refund; uint64-scale WAD'=1e6 RAY'=1e9).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [makerdao/dss](https://github.com/makerdao/dss) `fa4f6630afb0624d04a003e920b0d71a00331d98`
  - `src/end.sol` sha256 `40eca7c82e6794a4dabfa9b6ae41f177dd3c0bafacefc14f060b88f52667adef` blob `14e17b195c82bf0266db7bb78252b7b689f8b42f`
  - License AGPL-3.0-or-later. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_maker_end_snip.lin`](src/lin_maker_end_snip.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/maker_end_snip_c11.c`](test/oracles/maker_end_snip_c11.c)
- **Transpilable kernel:** [`test/oracles/maker_end_snip_kernel.c`](test/oracles/maker_end_snip_kernel.c)
- **Proofs (lin-open only):** `examples/maker_end_snip/` and `make maker-end-snip-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256. Not a production End replacement.

Named goldens (uint64-scale):

| id | inputs | result |
|---|---|---|
| snip art | tab=1.1e17 rate=1e9 | **110e6** |
| snip rate kink | rate=1.1e9 | **100e6** |
| floor remainder | tab=1e17+1 | **100e6** |
| snip tag unset | tag=0 | **0** |
| snip Art' | Art=1000e6 | **1110e6** |
| skip ok | bid=8e16 | **1** |
| skip bid | bid=8e16 | **8e16** |
| skip tab | tab=1.1e17 | **1.1e17** |
| Art wrap | Art=7e18 art=3e18 | **0** |

`tag` / `rate` / `tab` / `lot` / `Art` / `bid` are arguments
(Solidity uses `dog.ilks`/`cat.ilks`/`clip.sales`/`flip.bids` SLOADs, `vat.suck`, `clip.yank`, `flip.yank`, `vat.hope` and `vat.grab`).
`7e18+3e18` fail-closes while naive i64 wraps. Distinct from End cage/skim/flow and thaw/pack/cash.

## Reproduce proofs (in lin-open)

```
make maker-end-snip-proof
```

## Not claimed

Uint256 / mainnet WAD=1e18 / RAY=1e27 / actual `vat.suck`, `clip.yank`, `flip.yank`, `vat.hope` or `vat.grab`.
LIN replacing Maker, Sky, or the EVM. TVL or dollar savings. zk soundness.
Hidden Vat / Dog / Cat / Clip / Flip SLOADs.
