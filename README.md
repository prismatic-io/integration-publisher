# Prismatic Integration Publisher

This GitHub Action imports and publishes a [Prismatic](https://prismatic.io/docs/) integration from your repository using the [Prism CLI](https://prismatic.io/docs/cli/). It supports code-native integrations (CNIs) and low-code integrations exported as YAML.

For a full walkthrough, see [GitHub Actions](https://prismatic.io/docs/api/github-actions/) in the Prismatic docs.

## Before you start

1. [Install Prism](https://prismatic.io/docs/cli/#installing-the-cli-tool), log in to the tenant you want to publish to, and print a refresh token:

   ```sh
   prism me:token --type refresh
   ```

2. Import the integration into that tenant once by hand, and note its ID. The action updates an existing integration; it doesn't create one. For a low-code integration, see [importing an integration's YAML definition](https://prismatic.io/docs/configure-prismatic/integrations-multiple-regions/#importing-an-integrations-yaml-definition). For a code-native integration, build it and run `prism integrations:import` from its directory.

3. In your GitHub repository or environment, save the values that the examples below use:
   - A secret named `PRISM_REFRESH_TOKEN` that contains the refresh token
   - A variable named `PRISMATIC_URL` that contains your [region's URL](https://prismatic.io/docs/configure-prismatic/deployment-regions/), such as `https://app.prismatic.io`
   - A variable named `INTEGRATION_ID` that contains the ID of the integration you imported

If your user belongs to multiple tenants in one region, you also need to set the `PRISMATIC_TENANT_ID` input. Run `prism me` to find your tenant ID and check which API Prism is configured for.

## Example usage

### Code-native integration

Install dependencies and build the integration before you run the action:

```yaml
name: Publish integration

on:
  push:
    branches:
      - main

permissions:
  contents: read
  pull-requests: read # Lets the action link the published version to its pull request

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Install dependencies
        run: npm install
        working-directory: src/my-cni

      - name: Build integration bundle
        run: npm run build
        working-directory: src/my-cni

      - name: Publish integration
        uses: prismatic-io/integration-publisher@v2
        with:
          PATH_TO_CNI: src/my-cni
          PRISMATIC_URL: ${{ vars.PRISMATIC_URL }}
          PRISM_REFRESH_TOKEN: ${{ secrets.PRISM_REFRESH_TOKEN }}
          INTEGRATION_ID: ${{ vars.INTEGRATION_ID }}
```

### Low-code integration (YAML)

A YAML integration has no build step. After checkout, pass `PATH_TO_YML` instead of `PATH_TO_CNI`:

```yaml
- name: Publish integration
  uses: prismatic-io/integration-publisher@v2
  with:
    PATH_TO_YML: integrations/my-integration.yml
    PRISMATIC_URL: ${{ vars.PRISMATIC_URL }}
    PRISM_REFRESH_TOKEN: ${{ secrets.PRISM_REFRESH_TOKEN }}
    INTEGRATION_ID: ${{ vars.INTEGRATION_ID }}
```

## Inputs

| Input                           | Required       | Default | Description                                                                                                                            |
| ------------------------------- | -------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `INTEGRATION_ID`                | Yes            |         | ID of the integration to publish, in the tenant that `PRISMATIC_URL` points to.                                                        |
| `PRISMATIC_URL`                 | Yes            |         | URL of the Prismatic API to publish to.                                                                                                |
| `PRISM_REFRESH_TOKEN`           | Yes            |         | Refresh token that grants access to the API at `PRISMATIC_URL`.                                                                        |
| `PATH_TO_CNI`                   | One of the two |         | Path to the code-native integration's source, usually the directory that contains its `package.json`. Use `.` for the repository root. |
| `PATH_TO_YML`                   | One of the two |         | Path to the integration's YAML file.                                                                                                   |
| `PRISMATIC_TENANT_ID`           | No             |         | Tenant to publish to. Required if your user belongs to multiple tenants in one region.                                                 |
| `CUSTOMER_ID`                   | No             |         | Customer ID to associate with the published version.                                                                                   |
| `COMMENT`                       | No             |         | Comment to include with the published version.                                                                                         |
| `MAKE_AVAILABLE_IN_MARKETPLACE` | No             | `false` | Set to `true` to make the published version available in the marketplace.                                                              |
| `OVERVIEW`                      | No             |         | Marketplace overview that describes the integration. Used only when `MAKE_AVAILABLE_IN_MARKETPLACE` is `true`.                         |
| `TEST_API_KEYS`                 | No             |         | API keys for test executions, by flow name. See [Providing test API keys](#providing-test-api-keys).                                   |
| `SKIP_COMMIT_HASH_PUBLISH`      | No             | `false` | Set to `true` to omit the commit hash from the version's metadata.                                                                     |
| `SKIP_COMMIT_URL_PUBLISH`       | No             | `false` | Set to `true` to omit the commit URL from the version's metadata.                                                                      |
| `SKIP_REPO_URL_PUBLISH`         | No             | `false` | Set to `true` to omit the repository URL from the version's metadata.                                                                  |
| `SKIP_PULL_REQUEST_URL_PUBLISH` | No             | `false` | Set to `true` to omit the pull request URL from the version's metadata.                                                                |
| `PRISM_VERSION`                 | No             | `^9`    | Version of the Prism CLI to install. Ignored if `prism` is already installed on the runner.                                            |

Provide exactly one of `PATH_TO_CNI` and `PATH_TO_YML`. The action fails if you provide both or neither.

If the action publishes the version but can't make it available in the marketplace, the action still succeeds. Check the job summary for the marketplace result.

## Outputs

| Output                             | Description                                            |
| ---------------------------------- | ------------------------------------------------------ |
| `PUBLISHED_INTEGRATION_VERSION_ID` | ID of the integration version that was just published. |

## Providing test API keys

When the action imports your integration, `TEST_API_KEYS` sets the API key that each flow uses for test executions. Pass a YAML mapping of flow name to API key inside a `|` block scalar, and keep the keys in secrets:

```yaml
- uses: prismatic-io/integration-publisher@v2
  with:
    PATH_TO_CNI: src/my-cni
    PRISMATIC_URL: ${{ vars.PRISMATIC_URL }}
    PRISM_REFRESH_TOKEN: ${{ secrets.PRISM_REFRESH_TOKEN }}
    INTEGRATION_ID: ${{ vars.INTEGRATION_ID }}
    TEST_API_KEYS: |
      orderSync: ${{ secrets.ORDER_SYNC_TEST_KEY }}
      inventoryPoll: ${{ secrets.INVENTORY_POLL_TEST_KEY }}
      Customer Webhook: ${{ secrets.CUSTOMER_WEBHOOK_TEST_KEY }}
```

- GitHub Actions inputs are strings, so the leading `|` is required. Without it, the workflow fails with `A mapping was not expected`.
- Flow names can contain spaces. Flow names and keys can't be empty or contain a literal `"`.
- Keys can contain shell metacharacters, because the action passes them through an environment variable instead of interpolating them into a shell command.
- The runner needs `yq` and `jq`. Both are preinstalled on GitHub-hosted Ubuntu runners.

## Documentation

- [GitHub Actions](https://prismatic.io/docs/api/github-actions/): authentication, multiple regions, and publishing components before the integrations that use them
- [Authentication in a CI/CD system](https://prismatic.io/docs/api/ci-cd-system/): refresh tokens and tenant IDs
- [Integrations in multiple regions](https://prismatic.io/docs/configure-prismatic/integrations-multiple-regions/): exporting, importing, and syncing integrations between tenants
- [Code-native integrations](https://prismatic.io/docs/integrations/code-native/): building integrations in TypeScript

## Related repositories

- [component-publisher](https://github.com/prismatic-io/component-publisher): GitHub Action that publishes custom connectors
- [example-project-structure](https://github.com/prismatic-io/example-project-structure): example repository that builds and publishes connectors and integrations with both actions

## Development

See [DEV.md](DEV.md).

## License

This repository is MIT licensed.
