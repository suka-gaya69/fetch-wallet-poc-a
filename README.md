# fetch-wallet-poc-a

Test page A (top origin) for the Fetch.ai / ASI Alliance Wallet bug-bounty PoC:
cross-origin iframe origin confusion (H-1) and zero-permission account
enumeration (H-2).

- Live page: https://suka-gaya69.github.io/fetch-wallet-poc-a/a.html
- Companion iframe B: https://ray5367.github.io/fetch-wallet-poc-b/b.html
- Full brief: see the audit workdir (not public).
- Repo: https://github.com/suka-gaya69/fetch-wallet-poc-a.git

No funds, no real wallet, test mnemonic only. The pages contain no
credentials and make no network requests except loading the iframe.
