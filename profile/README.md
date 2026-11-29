<p align="center">
  <img src="cover.png" alt="Setoff, the confidential STARK rollup on QoreChain" width="100%">
</p>

<h3 align="center">Setoff — the confidential STARK rollup on QoreChain</h3>
<p align="center"><b>No outsider sees the obligations. Anyone can verify the netting.</b></p>

Payment companies owe each other money all day. With Setoff, each debt is an encrypted note that only the companies
in the clearing round can read; once per round they pay only the difference, and anyone can check **on chain** that
those few payments are exactly what the notes add up to, without seeing a single note.

**What makes it different**

- **A STARK verified on chain.** The netting of each epoch is proven with a hash-based STARK (no trusted setup, no
  elliptic curve) and verified in Solidity on QoreChain's EVM: FRI, Merkle paths, constraints, proof of work.
- **Post-quantum end to end.** Obligations sealed with ML-KEM-1024; every debtor signature, member co-signature and
  batch anchor in ML-DSA-87, checked with QoreChain's `pqcVerify` precompile.
- **A court that refuses to pay unproven nets.** Margins move only after the STARK and every signature have been
  checked on chain.
- **Watchtowers for the whole network.** Every rollup on the QoreChain testnet is re-executed and its anchors
  checked, in the open.

**Check it yourself, no key needed**

```bash
git clone https://github.com/setoff-fi/setoff && cd setoff && npm ci && cd ops && npm run judge
```

**Live app: [setoff-fi.github.io/setoff](https://setoff-fi.github.io/setoff/)** — verify a STARK proof in your browser.

Start with the [judge's page](https://github.com/setoff-fi/setoff/blob/main/JUDGES.md) ·
[README](https://github.com/setoff-fi/setoff#readme) ·
[security derivation](https://github.com/setoff-fi/setoff/blob/main/docs/SECURITY.md) ·
[limits, stated plainly](https://github.com/setoff-fi/setoff/blob/main/LIMITS.md)

<sub>Built on the QoreChain testnet (qorechain-diana) for Build Before Q-Day. MIT licensed.</sub>
