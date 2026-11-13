# AGENTS.md

## Project intent

Sign in with Dash is a testnet-first reference implementation for passwordless
website authentication using Dash Platform identities and DPNS names.

## Safety

- Treat recovery phrases and derived private keys as secrets capable of causing
  serious loss or identity compromise.
- Never place a real recovery phrase, private key, WIF, production credential,
  or unredacted secret in source, fixtures, logs, screenshots, issue text, or
  documentation.
- Use generated testnet-only phrases and identities for development.
- Do not add payment, transfer, withdrawal, identity-update, or arbitrary
  message-signing features without updating the threat model first.
- The authenticator must show the relying-party domain, requested action, Dash
  name, and expiration before asking for approval.
- Authentication requests must be domain-bound, short-lived, single-use, and
  rejected closed when validation is incomplete.
- Capability URL tokens must be at least 256 bits; request bodies with nonces
  must not be cacheable; full capability URLs must not be retained in logs.
- Treat successful DAPI/SDK Platform reads as valid; if Platform is
  unavailable, login fails (no session without verification).
- No free-form approval statements, confirmation codes, or required BLE
  proximity in the MVP.

## Development

- Keep protocol types and test vectors independent from the demo website and
  Android UI.
- Prefer current Dash Platform primary sources and pinned dependencies.
- Do not infer production support from an experiment or old pre-mainnet sample.
- Keep testnet and mainnet visibly distinct. Mainnet remains disabled until a
  dedicated security review.
- Use `rg` for local search.
- You may commit and push documentation and specification changes, and other changes that do not modify code, without asking, as long as the documentation does not conflict with the current public code.
- You may commit and push critical security patches without asking, but alert Ron immediately.
- Do not commit or push other code changes until the user has tested and approved them. Others may be using these repos, and untested code could cause problems for them. This does not change any rules about merging.

## Documentation

- Keep `README.md` and `AGENTS.md` in the project root.
- Put specifications, research, plans, and other documentation in `docs/`.
- Update `docs/DECISIONS.md` when an architectural or protocol decision is made.

