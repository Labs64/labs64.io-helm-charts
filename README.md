# Labs64.IO :: Helm Charts

**Kubernetes charts for every Labs64.IO module, and the installer that puts them to work.** Every Labs64.IO module has its own standalone chart, and the `labs64io-ecosystem` umbrella chart installs the platform together. The `install.sh` installer puts the platform on any cluster and checks it with a smoke test; its Quickstart profile is for evaluation only, because its demo identity provider issues a token to anyone.

[![CI](https://img.shields.io/github/actions/workflow/status/Labs64/labs64.io-helm-charts/labs64io-release-charts.yml?label=CI&logo=github)](https://github.com/Labs64/labs64.io-helm-charts/actions/workflows/labs64io-release-charts.yml)
[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/labs64io-helm-charts)](https://artifacthub.io/packages/search?repo=labs64io-helm-charts)
[![📖 Documentation](https://img.shields.io/badge/📖-Documentation-AB6543.svg)](https://labs64.io/docs/getting-started/deploy-to-kubernetes.html)
[![Labs64.IO Ecosystem](https://img.shields.io/badge/Labs64.IO-Ecosystem-E14817.svg?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii01IC01IDE1NSAxNTUiPjxwYXRoIGZpbGw9IiNmZmYiIGQ9Ik0zIDNoMTM5djEzOUgzWk02OSAzdjEzOWg3VjNaTTQzIDQzdjU5aDI2VjQzWk03NiA0M3Y1OWgyNlY0M1oiLz48cGF0aCBmaWxsPSIjYmJiIiBkPSJNNDkgNDloNDd2NDdINDlaIi8%2BPC9zdmc%2B)](https://labs64.io)

<p align="center"><img src="assets/helm-charts-hero.svg" alt="Helm Charts: The umbrella chart as a container ship: Traefik, Auth Gateway, Cerbos and AuditFlow are on board, Checkout and Customer Portal are optional, and a crane lowers Payment Gateway into place." width="880"></p>

## The Labs64.IO Ecosystem

The Helm charts are part of the [Labs64.IO Ecosystem](https://labs64.io). Their documentation is at [labs64.io/docs/operate-manage/kubernetes-helm-setup](https://labs64.io/docs/operate-manage/kubernetes-helm-setup.html); [all modules are listed in the documentation](https://labs64.io/docs/services/).

---

<p align="center">
  <a href="https://labs64.io"><img alt="Labs64.IO" src="https://labs64.io/docs/assets/images/labs64-logo.png" width="110"></a><br>
  <sub>Made by the <a href="https://labs64.io">Labs64</a> team and community.</sub>
</p>
