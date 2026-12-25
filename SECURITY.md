# Security Policy

## Scope

Moultium welcomes reports of conventional security vulnerabilities and significant mathematical or formal soundness defects in its tools. A defect may be relevant to security or assurance even if it does not involve a conventional exploit, particularly where users rely on a documented correctness guarantee.

This public repository provides the reporting channel for the Moultium family of tools. The product source repositories are not published here.

### Security and assurance issues

Examples include:

- Memory unsafety, unintended code execution, data disclosure or modification.
- Unsafe processing of untrusted input or unexpected resource consumption that bypasses documented limits.
- Vulnerabilities in interfaces, bindings, dependencies, build processes or distributed artifacts.
- Significant violations of documented mathematical or semantic soundness guarantees, invalid proof certificates, false verification success, or incorrect claims of completeness.

Ordinary bugs, expected computational limitations, minor performance issues and feature requests normally belong in the [issue tracker](https://github.com/moultium/moultium/issues). Not every correctness defect is a security vulnerability or warrants an advisory or CVE; the circumstances and actual impact matter.

## Versions and support

Reports about any identifiable version, including previews and authorised development versions, are welcome. Reproducing an issue on the latest available version, where practical and safe, helps identify whether it is still present.

No version is designated as having guaranteed security support. There is no fixed support period, long-term support designation, guaranteed maintenance or backport policy. Updates, fixes, mitigations and release decisions are discretionary.

## Reporting a vulnerability privately

Use the [private vulnerability reporting form](https://github.com/moultium/moultium/security/advisories/new) advertised in the Moultium README, if available. If the form is unavailable, use an existing confidential contact with the maintainer. If you have no private contact route, you may ask for one through the public repository without describing any vulnerability, affected system or confidential information.

Do not post unresolved vulnerability details, proof counterexamples with exploitable implications, credentials, confidential models, or private source code in public issues, discussions or pull requests. Do not disclose other people's data. Share only the minimum necessary information through a suitable private channel.

Useful information includes:

- The affected product, component, exact release or commit identifier and relevant configuration.
- Platform, architecture, feature flags, dependencies and tooling versions, if relevant.
- Expected and actual behaviour, and the documented guarantee that appears to be violated.
- Safe reproduction steps, a minimal example or mathematical counterexample, and any prerequisites.
- Potential impact, scope, and any known mitigation or suggested correction.

Please redact confidential data and avoid including secrets even in a private report.

## Assessment and disclosure

A report may be assessed for reproducibility, severity, affected versions, security or assurance implications and available mitigations. Depending on the circumstances, possible actions include further investigation, a request for clarification, a fix, a mitigation, a release or an advisory.

Please allow a reasonable opportunity for private assessment before disclosing details, and seek to coordinate any publication with the maintainer. There is no fixed disclosure timetable. Where appropriate and at the maintainer's discretion, an advisory may describe the affected product and versions, impact, mitigations and any corrected releases, and may credit the reporter with their consent.

This policy does not promise acknowledgement, a response, a resolution, a fix, a release, an advisory, a CVE, credit, a reward or any particular timescale.

## Responsible research

Keep testing within systems, data and environments you are authorised to use. Avoid disrupting services, accessing other users' data, or distributing proprietary source or confidential information. This policy does not grant permission to access systems, extend any licence, or establish a bug bounty or safe-harbour arrangement.

## Security limitations

Rust, testing, formal verification and mathematical proofs are assurance measures, not a guarantee that a product is free of security vulnerabilities or correctness defects. Assess the software's suitability for the intended application, particularly where safety-critical or security-critical decisions depend on its output.

Any published security advisories can be found on the [Moultium security page](https://github.com/moultium/moultium/security/advisories).
