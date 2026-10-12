# No More AI FOMO deployment

Public URL: https://fomo.first-dollar-test.com/

Configured on 2026-10-12 in AWS account `472443812009`:

- Existing S3 website origin: `no-more-fomo-daily.s3-website-ap-southeast-1.amazonaws.com`.
- CloudFront distribution: `E5D4J34AKBIOW` (`d2kr92zc3pqh8d.cloudfront.net`).
- HTTPS redirects, HTTP/2, IPv6, compression, and TLS 1.2 minimum.
- ACM certificate in `us-east-1`: `arn:aws:acm:us-east-1:472443812009:certificate/ae8d7c3f-a328-49f8-a767-b226c2c07873`.
- Route 53 zone: `first-dollar-test.com`, `Z0884269MUU3MPGJWGYV`.
- `fomo` A and AAAA aliases point to CloudFront. Keep the ACM validation CNAME for automatic renewal.
- The apex and `api` records continue to serve the existing First Dollar Test project.

Daily deployment continues through the scoped `fomo` IAM profile. The IAM user
`fomo-daily-website-deployer` can invalidate only this CloudFront distribution.
Local defaults live in `~/.no-more-fomo/deploy.env`; they contain no credentials.

To restore these defaults on another machine, create that file with:

```bash
: "${BUCKET:=no-more-fomo-daily}"
if [ "$BUCKET" = "no-more-fomo-daily" ]; then
  : "${AWS_PROFILE:=fomo}"
  : "${AWS_DEFAULT_REGION:=ap-southeast-1}"
  : "${CF_DISTRIBUTION_ID:=E5D4J34AKBIOW}"
  : "${SITE_URL:=https://fomo.first-dollar-test.com}"
fi
```

AWS credentials for the scoped `fomo` profile must be configured separately.

```bash
bash ~/.agents/skills/no-more-fomo/scripts/deploy-s3.sh
```

The script uploads digest pages and homepage data, then invalidates `/*`.
Caller-provided environment variables take precedence over local defaults.

Verified after setup: HTTPS returns 200 for the homepage, archive, homepage JSON,
English and Chinese 2026-10-12 digests, and an article detail page. HTTP redirects
to HTTPS. A real daily deployment and scoped CloudFront invalidation succeeded.
Final AWS status: ACM `ISSUED`, CloudFront `Deployed`, DNS `INSYNC`, invalidation
`Completed`. Midscene verified the homepage brand, latest date, and navigation
with no visible layout errors.
