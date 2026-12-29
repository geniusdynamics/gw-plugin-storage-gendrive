# Gen Drive storage for Gen Workspace

**Status: planned.** This repository is an MIT-licensed project skeleton. It does not contain an installable plugin or a working storage connector.

The planned adapter will let Gen Workspace store system objects such as avatars, branding assets, and backups in Gen Drive over authenticated WebDAV. It will use a tenant-bound service grant restricted to `/webdav/orgs/{org_id}/_system/`. Gen Drive owns its backing storage and credentials. Personal files use the tenant's separately selected Drive provider; system objects stay out of the personal picker and ordinary shares.

## Plugin identity

- Repository key: `geniusdynamics/gw-plugin-storage-gendrive`.
- Future `mailflare.id`: `gw-plugin-storage-gendrive`, as derived from that owner-qualified key by the current resolver.
- Runtime `StorageConnector.id`: `oxicloud-webdav`, as specified in [Architecture Decisions §7.4](https://github.com/geniusdynamics/gen-workspace/blob/main/ARCHITECTURE-DECISIONS.md#74-storage-adapter-and-delivery).

The architecture gives `plugin-storage-oxicloud` as an example repository and manifest ID. The requested `gw-plugin-storage-gendrive` repository name produces a different manifest ID under the current resolver. The runtime ID stays `oxicloud-webdav`; reconcile the naming in the release specification before pinning a release.

## Integration boundary

The current Workspace SDK is `@mailflare/plugin-sdk` 1.4.0. A future release needs a real `./platform` default export implementing `StorageConnector`, including synchronous `open(env): R2Bucket | null`, plus a verified `mailflare.sdk` range. The host must pass verified, immutable tenant context for both requests and background jobs before the connector can open a bucket. The current Workspace selector gives `COWORKINC_STORAGE` precedence over `MAILFLARE_STORAGE`.

Identity uses the shared Genius ID (Zitadel) public OIDC issuer `https://id.${ROOT_DOMAIN}` and the `GENIUSID_*` contract. Bind each storage operation to the verified active `org_id` and an audience-appropriate grant. Missing tenant context or a missing grant must stop the operation.

Before release, verify tenant isolation, the R2-shaped WebDAV object and multipart behavior, sanitized health diagnostics, and inclusion in a build pinned to the exact plugin release.

## License

[MIT](LICENSE) © 2026 Genius Dynamics.
