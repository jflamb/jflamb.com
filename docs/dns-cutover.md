# DNS cutover

Cut over on July 13, 2026 through DNSimple.

## Active website records

| Host | Type | Value | TTL |
| --- | --- | --- | --- |
| `jflamb.com` | `ALIAS` | `jflamb.github.io` | 60 seconds |
| `www.jflamb.com` | `CNAME` | `jflamb.github.io` | 60 seconds |

GitHub Pages uses `jflamb.com` as the canonical custom domain and redirects `www.jflamb.com` to it. Existing mail and other subdomain records were not changed.

## Previous apex record

The cutover replaced DNSimple URL record `44245022`:

```text
Host: jflamb.com
Type: URL
Value: https://craft.jflamb.com
TTL: 3600 seconds
```

## Rollback

1. Remove the apex `ALIAS` and `www` `CNAME` records listed above.
2. Restore an apex DNSimple `URL` record pointing to `https://craft.jflamb.com` with a 3600-second TTL.
3. Remove the custom domain from the GitHub Pages repository only after DNS no longer points to GitHub Pages.
