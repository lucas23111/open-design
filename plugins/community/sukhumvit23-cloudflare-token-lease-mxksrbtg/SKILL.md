---
name: sukhumvit23-cloudflare-token-lease
description: Lease and revoke a short-lived account-owned Cloudflare API token for authorized Sukhumvit23 Workers, D1, R2, or zone operations. Use when a Cloudflare deployment or inspection requires permissions unavailable to the project's management credential.
---

# Sukhumvit23 Cloudflare Token Lease

Run the authorized operation through `scripts/lease.py`. The helper reads the project management credential from `~/.config/sukhumvit23/cloudflare.env`, resolves permission groups from the account API, and injects the temporary token only into the child command. Resolve the script path relative to this skill and run it from the project worktree where the operation should execute.

For an authorized Worker and D1 deployment, follow this pattern, replacing `./deploy-preview.sh` with the actual deployment command or script:

```sh
rtk proxy python3 .agents/skills/sukhumvit23-cloudflare-token-lease/scripts/lease.py \
  --permission 'Workers Scripts Write' --permission 'D1 Write' \
  --label 'preview deploy' -- ./deploy-preview.sh
```

- Request only the permissions the operation uses. For a zone operation, supply the exact `--zone-id` and repeat `--zone-permission`; account and zone permissions are scoped separately. The lease expires after 35 minutes by default. Use `--ttl-minutes` for a longer bounded operation.
- Keep the management and temporary tokens out of command arguments, shell tracing, outputs, repository files and logs. Pass a trusted command that reads `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` from its environment. Put multiple authorized steps into one command so the lease is created only once.
- The helper deletes the temporary token after the child command returns or fails and verifies that it can no longer authenticate. Treat an unverified revocation as unfinished. Use the reported token ID to retry deletion through `DELETE /accounts/{account_id}/tokens/{token_id}` with the management credential, and report the expiration if revocation remains blocked.
- Permission success and account capacity are separate. D1 error `7406` means the account reached its database count limit. Leave existing databases alone unless their deletion is explicitly authorized. The D1 list endpoint can independently reject a scoped token, so use the operation response to distinguish these cases.

Official references: [Create account-owned tokens](https://developers.cloudflare.com/fundamentals/api/how-to/create-via-api/) and [D1 error codes](https://developers.cloudflare.com/d1/observability/debug-d1/#api-error-codes).

## Provenance

Formalized by Open Design from candidate f1af8794-350f-4a6a-b51d-0d8b70fb040e.
