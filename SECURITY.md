# Security policy

## Reporting a vulnerability

Do not open a public issue for an exploitable bug. Contact the maintainers privately
(GitHub security advisory or the address published in the repository profile) with:

- affected contract/script and commit,
- reproduction steps or a failing test,
- impact (funds at risk, governance bypass, denial of service).

## Secrets in this repository

`deployer.json` was committed to git history in an early revision. Treat that key as
compromised:

- it must never be reused for a production deployment;
- it must never be re-added to the working tree;
- if any contract still lists it as an owner/admin, rotate the owner.

`.gitignore` now blocks `deployer.json`, keystores, PEM/key files and wallet
directories. Removing the value from the latest commit does **not** remove it from
history; a history rewrite is required before publishing the repository to a wider
audience.

## Deployment checklist

1. Generate keys offline; keep them out of the repository and CI logs.
2. Deploy from a clean checkout with a pinned lockfile.
3. Verify the deployed code hash on-chain before transferring ownership.
4. Do not transfer ownership to `DAOVoting` until its quorum math is fixed; the current
   contract compares a TON vote sum with a GSTD-denominated threshold and cannot reach
   quorum in practice.
