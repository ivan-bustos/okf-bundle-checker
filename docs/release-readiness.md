# Beta.2 status and release handoff

`1.0.0-beta.2` targets OKF v0.3 and retains v0.2 compatibility. Its release uses
the `beta` npm tag, leaving `latest` untouched.

| Item | Target |
| --- | --- |
| Package / CLI | okf-bundle-checker / okf-checker |
| Version / npm tag | 1.0.0-beta.2 / beta |
| Node / CI | Node 22 and 24; Linux, macOS, Windows |
| Spec pins | [v0.3](spec-pin-v03.json), [v0.2](spec-pin.json) |
| Report | schemaVersion 1; selected specVersion 0.2 or 0.3 |
| Scope | [Normative audit and limitations](v03-support.md) |

Before publication, select an exact reviewed commit and verify its CI matrix.
Run `npm ci --ignore-scripts`, `npm run check` and `npm run smoke:ci`. Inspect the
packed file list, verify the tarball checksum and confirm that the version is
unused on npm. After publishing, verify the npm version, `beta` tag and artifact
integrity. A green build or a GitHub tag does not establish npm publication.

The beta does not claim full OKF consumer support, trust tiers, runtime
attestation, metadata-path graph construction or semantic correctness. See the
[installation guide](installation-ci.md) for source/local-package usage.
