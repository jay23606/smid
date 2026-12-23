# Security

Smid’s default surface is research libraries for offline specialization and
exactness tooling. Treat the runtime and especially the optional `ops/` lab
harness as **untrusted for production** until you have audited them yourself.

## Reporting

Please do not open a public issue for a security problem.

Report it privately through GitHub's private vulnerability reporting: go to
the [Security tab](https://github.com/skelf-labs/smid/security) and choose
**Report a vulnerability**, or open
<https://github.com/skelf-labs/smid/security/advisories/new> directly. Include:

- affected revision (git SHA)
- impact description
- minimal reproduction if available

Do not open a public GitHub issue for credential leaks, remote code execution,
or provider-account takeover paths until a fix or disclosure plan exists.

We will acknowledge the report, keep you updated while we work on a fix, and
credit you in the advisory unless you ask us not to.

## Supported versions

Security fixes go into the latest release and `main`.

## Notes

- Never commit `.env`, keys, or provider credentials. Use `.env.example` as the
  shape only; lab tools take `--env-file` explicitly.
- Paid GPU workflows (`ops/`) require `--confirm-spend`. Destructive provider
  cleanup requires `--destroy --confirm-destroy`.
- Prefer typed clients over hand-built provider URLs. Do not put secrets in
  query strings.
- Campaign onstart paths are designed for short-lived presigned object URLs
  rather than long-lived storage keys on rented machines.
