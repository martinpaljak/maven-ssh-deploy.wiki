# Martin's Manifesto

> [!TIP]
> Why run your own Maven repository? Why sign commits? Why bother?

- Have reproducible builds - Git commit X produces a binary with hash Y. Always.
- Sign all (most) of your Git commits. _Always_ sign the release tags.
- SSHSIG is superior to PGP - simple, fast, understandable.
- Kerckhoff was right. Public keys in git (verifiable), not SaaS configs.
- Keep your (SSH) keys in hardware. Use a FIDO device like Yubikey or TPM or Secure Enclave.
- Do not depend on (US) cloud providers (too much). Cloud is someone else's computer.
- Github is nice, but what happens if you get locked out?
- Git is like the internet - distributed, p2p, verifiable. Make use of these properties.
- Maven Central is convenient, but yet another SPOF.
- RSS was Good. Really good. Facebook, Tiktok, the new Twitter - brainrot. Prefer humans over algorithms.
- Digital sovereignty is not an "extra feature", it is the "basic requirement".
- Have a backup (plan). Like the cash for the times when _beep-beep_ payments don't work.
- Keep it simple, keep it auditable. Automate verifiable paranoia (checksums, signatures, sources).
- Cables get cut, satellites get tantrum-disconnected, design accordingly (offline).
- If they can revoke it remotely, you were only renting.

---

Upgrading from v1, which deployed with rsync, to v2, which publishes with
[m2ssh](https://github.com/martinpaljak/m2ssh): **[Upgrade](Upgrade)**.
