The following steps are required to create a new branch for a new Kubernetes release:

1. Create new [Label](https://github.com/IBM-Cloud/cloud-provider-ibm/labels) for the new release.  "release-1.xx"

1. Create new branch for this new Kubernetes release
   - Select the current branch from which the new branch will be created. 
   - In the `Find or create a branch...` field under the `Branch` drop-down menu, enter the new branch name `release-<major>.<minor>` where `<major>.<minor>` is the Kubernetes major and minor version (e.g. `release-1.35`)

1. Update [dependabot.yml](https://github.com/IBM-Cloud/cloud-provider-ibm/blob/release-1.34/.github/dependabot.yml) configuration

1. Update [kube-update.yml](https://github.com/IBM-Cloud/cloud-provider-ibm/blob/release-1.34/.github/workflows/kube-update.yml#L36) Github Action workflow 

1. Update [golangci-update.yml](https://github.com/IBM-Cloud/cloud-provider-ibm/blob/release-1.34/.github/workflows/golangci-update.yml#L14) Github Action workflow 

1. `go.mod` and `go.sum` dependencies are kept up to date with the [dependabot](https://github.com/IBM-Cloud/cloud-provider-ibm/actions/workflows/dependabot/dependabot-updates). 
   Dependabot will not generate the initial pull request to update the `go.mod` from prior version of k8s modules to an "alpha" version.
   The initial `go.mod` update for the new release needs to be done manually.
   
   - Ensure you have correct version of GO installed on laptop
   - Checkout the new release branch that just created 
   - Update `go.mod`:
     - Change each of the direct `k8s.io` modules to new release/patch level
     - Remove all indirect references to `k8s.io` modules that are using the old release
   - Run: `go mod tidy`
   - Check the `go.mod` that it contains the correct version of GO, if not then edit it manually and rerun: `go mod tidy`
   - Create pull request
   - Get the pull request reviewed and merged

1. The new branch needs to be made the "default" branch for the repository. This is done in the repo [Settings](https://github.com/IBM-Cloud/cloud-provider-ibm/settings) under the `Branches` tab
