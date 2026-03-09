The following steps are required to create a new branch for a new Kubernetes release:

1. Determine the version of latest [Kubernetes Releases](https://github.com/kubernetes/kubernetes/releases) such as "v1.36.0-alpha.2".

1. Click on that release to get to the Github source code. Locate the [go.mod](https://github.com/kubernetes/kubernetes/blob/v1.36.0-alpha.2/go.mod) to determine the GO version for this new release

1. Create new [Label](https://github.com/IBM-Cloud/cloud-provider-ibm/labels) for the new release: "release-1.xx"

1. Create a new branch for the new Kubernetes release
   - Bring up the top level, [default page](https://github.com/IBM-Cloud/cloud-provider-ibm) of this repo
   - In the `Branch` drop-down menu, enter the name for the new branch: `release-<major>.<minor>` where `<major>.<minor>` is the Kubernetes major and minor version (e.g. `release-1.36`)

1. Locally check out the new branch and make the following updates:

   - Update [dependabot.yml](https://github.com/IBM-Cloud/cloud-provider-ibm/blob/release-1.36/.github/dependabot.yml) configuration
   - Update [kube-update.yml](https://github.com/IBM-Cloud/cloud-provider-ibm/blob/release-1.36/.github/workflows/kube-update.yml#L36) Github Action workflow
   - Update [golangci-update.yml](https://github.com/IBM-Cloud/cloud-provider-ibm/blob/release-1.36/.github/workflows/golangci-update.yml#L14) Github Action workflow 
   - Update `go.mod`:
       - Update the [GO version](https://github.com/IBM-Cloud/cloud-provider-ibm/blob/release-1.36/go.mod#L3)
       - Update each of the [direct `k8s.io` modules](https://github.com/IBM-Cloud/cloud-provider-ibm/blob/release-1.36/go.mod#L15-L21) to new release/patch level (such as v0.36.0-alpha.2)
         - NOTE: The k8s.io libraries are `v0.` where as the actual Kubernetes release is `v1.`
       - Remove all indirect references to the `k8s.io` modules

1. Update the GO version installed on laptop to match this Kubernetes release GO version (it is OK for laptop to be at a newer version of GO)

1. Run: `go mod tidy` to download the GO dependencies and refresh the `go.sum` file with the new libraries 

1. Run: `make all` to perform a local build of the repo. Fix all errors until the the new branch compiles cleanly.

1. Check in / merge the changes to the new branch

1. Make sure the Github actions build the branch cleanly

1. Set the new branch to be the "default" branch. This is done in the repo [Settings](https://github.com/IBM-Cloud/cloud-provider-ibm/settings) under the `General` tab

1. Delete files no longer needed in the previous "default" branch:
   - .github/workflows/dispatch-pr-create.yml
   - .github/workflows/golangci-update.yml
   - .github/workflows/kube-update.yml
   - .github/dependabot.yml

1. Update the [Kubernetes-to-OpenShift-releases](https://github.com/IBM-Cloud/cloud-provider-ibm/wiki/Kubernetes-to-OpenShift-releases) Wiki page with the new release

1. Update all references/links on this Wiki page to the new release.  

1. Within 24 hours, the [kube-update.yml](https://github.com/IBM-Cloud/cloud-provider-ibm/blob/release-1.36/.github/workflows/kube-update.yml#L36) Github Action workflow will run and create a PR to update the remaining files in the new branch to the new Kubernetes release
