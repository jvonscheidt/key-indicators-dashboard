# Deployment (Azure App Service)

The dashboard runs on Azure App Service at
<https://key-indicators-dashboard.azurewebsites.net>: app
`key-indicators-dashboard` in resource group `market-dashboard-rg`
(Switzerland North, B1), subscription *Visual Studio Professional
Subscription* in the *von Scheidt Consulting - Dev* tenant.

## Provisioning

Infrastructure (resource group, Linux Python App Service plan/webapp,
`FRED_API_KEY` app setting, Oryx build flag, websockets, Always On, and
`startup.sh` as the launch command) is provisioned by
`scripts/azure-provision.sh`, which is idempotent and can be re-run to
update:

```bash
az login
az account set --subscription <subscription-id>
FRED_API_KEY=xxxx ./scripts/azure-provision.sh

# override defaults as needed:
APP_NAME=my-unique-name LOCATION=switzerlandnorth SKU=B1 \
  FRED_API_KEY=xxxx ./scripts/azure-provision.sh
```

`APP_NAME` must be globally unique. The FRED key comes from the environment,
so `.streamlit/secrets.toml` is never deployed.

## CI/CD

Deployment authenticates with OIDC (federated credentials, not a
publish-profile secret): the Entra app registration
`gh-key-indicators-dashboard-deploy` trusts
`repo:jvonscheidt/key-indicators-dashboard:ref:refs/heads/main` and holds
*Website Contributor* on the web app only. Its IDs live in the repository
secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID`.

On push to `main`, `.github/workflows/ci.yml` runs Black, Ruff, and pytest.
A successful CI run triggers `.github/workflows/deploy.yml` to build and
deploy to the `key-indicators-dashboard` App Service via
`azure/webapps-deploy`. CI also runs on pull requests, but its `gate` job
only deploys a commit that:

- comes from a CI run triggered by a **push** to this repository (pull
  requests, including fork branches named `main`, never deploy);
- is still the tip of `main` (an older run finishing late is skipped);
- for a manual **Run workflow**, was dispatched from `main` and has a
  passing push-triggered CI run.

Deploys are serialised by a `deploy-production` concurrency group.

> **Careful:** don't connect the app through the Portal's Deployment Center
> wizard — it generates its own workflow and secrets and can silently
> overwrite `deploy.yml`. If you do, diff the result against git afterward.
