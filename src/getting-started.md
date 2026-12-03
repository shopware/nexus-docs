---
nav:
    title: Getting Started
    position: 2
---

# Getting Started

## Prerequisites

- Shopware 6.7 or newer
- Nexus service activated
- Active Shopware services
    - Accept Shopware Service T&C's
    - Activate Nexus service
    - Register shop in your Shopware Account if not already done

## Accessing Nexus

- Log in via Shopware SSO (Ory / OIDC)
- After authentication, Nexus redirects to a demo workflow
- The workflow becomes functional once your shop is connected

## Connecting Your Shopware Shop

Your shops are pulled from the Shopware Business Platform.

:::warning
Only the first company linked to your user account is used. As such, only shops linked to that first company will be available in Nexus.
:::

## Create workflow

To create a workflow, follow the instructions in the [user documentation](https://docs.shopware.com/en/shopware-6-en/shopware-services/shopware-nexus).

## Tips for reliable workflows

| Situation                     | Recommendation                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------- |
| Trying out a new workflow     | Connect a staging shop and test against it before going live                    |
| Investigating a failed run    | Open the run in the execution view and inspect each node's payload              |
| Going back to an earlier state | Save often, and restore a published version from the **Versions** panel        |
| Events delivered more than once | Design workflows so that running them twice has the same result (idempotent) |
