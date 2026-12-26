# Security

## Report a problem privately

Write to contact@sitewalkseo.com with the steps to repeat it. Please do not open a public issue for a security problem.

This covers the self-hosted server in this repository and the hosted service at [sitewalkseo.com](https://sitewalkseo.com/). Please do not run load tests, or look at other people's data, on the hosted service.

## Supported versions

Fixes go into the newest [release](https://github.com/eticastudio/technical-seo-audit-and-site-monitoring-mcp/releases). Update with `./setup.sh --update`.

## Before you put it on the internet

The self-hosted server has no sign-in of its own. By default it only answers on your own machine (`127.0.0.1:5081`). If you publish it, put it behind something that checks who is connecting. See [Getting started](docs/GETTING-STARTED.md).
