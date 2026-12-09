<p align="center"><img src="assets/clavys-banner.jpg" alt="Clavys: locked before the clock runs out"></p>

<h3 align="center">A post-quantum vault on Robinhood Chain, with a public alarm that goes off the day quantum computers break ECDSA.</h3>

<p align="center">
  <a href="https://clavys.org">clavys.org</a> ·
  <a href="https://clavys.org/app/">Open the vault</a> ·
  <a href="https://clavys.org/docs/">Docs</a> ·
  <a href="https://clavys.org/exposure/">Exposure check</a> ·
  <a href="https://x.com/clavysvault">X</a>
</p>

---

**Clavys** is a smart-contract vault whose keys are post-quantum. The browser makes the keys; the contract on chain checks every signature itself.

| Key | What it does |
|---|---|
| **ML-DSA-65** (FIPS 204) | the primary key, signs every action, verified in full on chain |
| **SLH-DSA-128s** (FIPS 205) | the recovery key, hash-based, used only to rotate the primary key |
| **Session keys** (hash-based, one-time leaves) | small everyday payments at ~250k gas, under per-token daily limits |

**The Q-Day tripwire.** Three canaries hold coins at addresses whose private keys nobody knows. The only way to move them is to break ECDSA. If one ever moves, the tripwire trips, anyone can confirm it on chain, and every Clavys vault switches to post-quantum-only mode: the ECDSA roles (daily key, agents, Sentinels) turn off and only ML-DSA-65 and SLH-DSA signatures can move funds. A keeper checks the canaries on its own, and anyone else can trip the wire too.

**For thefts that are not quantum.** Guard (big transfers wait in a queue you can cancel, 24 hours is the suggested delay), Sentinel (a second key that can freeze and can send funds only to your safe address), Evacuate and Migrate.

### Open source

The contracts, the on-chain ML-DSA-65 / SLH-DSA-128s / hash-signature verifiers and their 52 tests: **[clavys-dev/clavys-contracts](https://github.com/clavys-dev/clavys-contracts)**.

### On chain, Robinhood Chain (4663)

| | Address |
|---|---|
| Vault factory (v4) | [`0x22aDc41033B2AE3f0d48Aef2EB3883A567F66cA1`](https://robinhoodchain.blockscout.com/address/0x22aDc41033B2AE3f0d48Aef2EB3883A567F66cA1) |
| Vault implementation | [`0xcd24d5831291f844B8c6Bcf24c97f3031C1f9e65`](https://robinhoodchain.blockscout.com/address/0xcd24d5831291f844B8c6Bcf24c97f3031C1f9e65) |
| Tripwire set (3 canaries) | [`0x512e1A7d0d59b595Cb58c517713C5AdAA594b7BB`](https://robinhoodchain.blockscout.com/address/0x512e1A7d0d59b595Cb58c517713C5AdAA594b7BB) |
| ML-DSA-65 verifier | [`0xC5EbF62be8262bc2e42719CC2807b9240aBbC7B7`](https://robinhoodchain.blockscout.com/address/0xC5EbF62be8262bc2e42719CC2807b9240aBbC7B7) |
| SLH-DSA-128s verifier | [`0x5eaD072121BE0aF10Bb40edb1498d65369033021`](https://robinhoodchain.blockscout.com/address/0x5eaD072121BE0aF10Bb40edb1498d65369033021) |
| Hash-signature verifier (session keys) | [`0xE77C02a21Fb53D5A5d883821f8e00b63DC419796`](https://robinhoodchain.blockscout.com/address/0xE77C02a21Fb53D5A5d883821f8e00b63DC419796) |
| Canaries | [`0xAeA3…f3b2`](https://robinhoodchain.blockscout.com/address/0xAeA32F48aa430A731a5C53E2182C5c379C7cf3b2) · [`0x7D47…d81f`](https://robinhoodchain.blockscout.com/address/0x7D47A2290a17965DAe9e902213f738FF5cDFd81f) · [`0x8eb7…AC5a`](https://robinhoodchain.blockscout.com/address/0x8eb70f6B313d286e8cdf3163232B75E0E577AC5a) |

Live tripwire status: [clavys.org/api/qday](https://clavys.org/api/qday)

### Read this first

- **Not audited.** The contracts went through an internal review by the team (its fixes are in the repo), not an external audit. Keep only small amounts in a vault until there is one.
- Post-quantum, not "quantum-proof": the vault uses NIST post-quantum signatures; nothing is proof against every future attack.

### Logo

| | Raw link |
|---|---|
| <img src="logo/clavys-logo.png" width="72"> | `https://raw.githubusercontent.com/clavys-dev/clavys-dev/main/logo/clavys-logo.png` (1024×1024) |
| <img src="logo/clavys-coin.png" width="72"> | `https://raw.githubusercontent.com/clavys-dev/clavys-dev/main/logo/clavys-coin.png` (1024×1024, transparent) |
