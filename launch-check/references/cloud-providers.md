# Cloud providers

Do not assume Vercel. First find which provider(s) this project really uses: look for `vercel.json`, `netlify.toml`, `wrangler.toml`, `amplify.yml`, `app.yaml`, `firebase.json`, `fly.toml`, `render.yaml`, `railway.json`, `Dockerfile`, `serverless.yml`, Terraform or Bicep files and CI workflows, and for the live site's response headers (`Server`, `X-Vercel-Id`, `CF-Ray`, `X-Amz-*`). If it is still unclear, ask the user. Then use that provider's names from the tables below.

Menu names change. If one is missing, say what to look for and point to the provider's official docs; never invent a menu path. A provider not listed (DigitalOcean, Hetzner, Heroku, a plain VPS) has the same jobs: find them in its docs. On a plain VPS, rollback, firewall and spend limits are yours to set up.

| Provider | Secrets and env vars | Logs | Roll back | Spend alert or cap | Rate limit or firewall |
|---|---|---|---|---|---|
| Vercel | Project → Settings → Environment Variables | Project → Logs | Deployments → an earlier one → Instant Rollback / Promote to Production | Settings → Billing → Spend Management | Project → Firewall |
| Netlify | Site configuration → Environment variables | Logs (deploys and functions) | Deploys → an earlier one → Publish deploy | Team billing → usage notifications | Rate limiting in the site's security settings (plan-dependent) |
| Cloudflare Pages / Workers | Settings → Variables and Secrets | Workers Logs, Pages deployment logs | Pages: Deployments → Rollback to this deployment | Billing → Notifications | Security → WAF → Rate limiting rules |
| AWS (Amplify, App Runner, ECS, Lambda) | Secrets Manager or SSM Parameter Store (Amplify: Hosting → Environment variables) | CloudWatch Logs | Redeploy the earlier build, image or task definition | AWS Budgets and billing alarms | AWS WAF rate-based rules |
| Google Cloud (Cloud Run, Firebase Hosting) | Cloud Run: Variables & Secrets, backed by Secret Manager | Cloud Logging | Cloud Run: send traffic to the earlier revision. Firebase Hosting: Release history → Rollback | Billing → Budgets & alerts | Cloud Armor rate limiting |
| Azure (Static Web Apps, App Service) | Environment variables, or Key Vault references | Log stream, Application Insights | App Service: swap deployment slots. Static Web Apps: redeploy the earlier commit | Cost Management → Budgets | Front Door WAF rate limiting |
| Render, Railway, Fly.io | Render: Environment. Railway: Variables. Fly: `fly secrets` | Dashboard logs, `fly logs` | Render: Events → Rollback. Railway: redeploy an earlier deployment. Fly: redeploy the earlier release | Usage and billing alerts (differ by plan) | Put Cloudflare in front |

Databases, for backup and access checks:

| Provider | Restore test | Who can reach it |
|---|---|---|
| Neon | Create a branch from a past point in time | Role passwords, IP allow list |
| Supabase | Dashboard → Database → Backups (point-in-time on paid plans) | Row-level security on every table |
| AWS RDS / Aurora | Restore to a point in time as a new instance | Security groups; not publicly reachable |
| Google Cloud SQL | Restore or clone a backup into a new instance | Authorized networks or private IP |
| Azure Database | Restore to a point in time as a new server | Firewall rules |
| Firebase (Firestore) | Scheduled backup or point-in-time recovery into a new database | Security Rules |

Whatever the provider, restore into a new scratch database, never over production.
