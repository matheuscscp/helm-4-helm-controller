First, initialize all the Git submodules in this repository:
- helm-3/
- helm-4/
- helm-controller/
- source-controller/
- pkg/

I need to implement support for Helm 4 in the Flux helm-controller.

Helm 4 is a major version upgrade from Helm 3. Helm comes with the
Chart API, which is a YAML API for defining and managing Helm charts.
Helm 3 supports the Chart API v2, while Helm 4 introduces Chart API
v3. The Helm maintainers intention is not to break the behavior of
v2 charts in Helm 4. In the worst case, the Helm 4 CLI may require
additional flags to provide the default behavior of Helm 3 with v2
charts. This means that all the behavior changes are being introduced
in Helm 4 with opt-in support for the Helm 3 legacy behavior.

Flux helm-controller is a GA software, currently in the version v1.4.
It implements the Flux HelmRelease API, which is a Kubernetes CRD
for applying and managing Helm charts declaratively. This API is
also GA and is currently in the version 2. My goal in Flux is to
implement support for the Helm Chart API v3 in the helm-controller,
without breaking changes, neither in the controller, nor in the
HelmRelease API. This means that I don't want to bump the major
version of the helm-controller, nor of the HelmRelease API.
Besides supporting the Helm Chart API v3 (with the Helm 4 behaviors),
I want to also keep supporting the Helm Chart API v2 with the Helm 3
behaviors by default, and I also want to provide an opt-in mechanism
to enable the Helm 4 behaviors when using v2 charts.

The helm-controller downloads the charts from the Flux source-controller,
which supports Git repositories, Helm repositories and OCI repositories.
Each controller is a Kubernetes pod running side-by-side in the flux-system
namespace of the Kubernetes cluster. The helm-controller uses the HTTP
API exposed by the source-controller to download the charts.

Both helm-controller and source-controller import the Go packages exposed
by Helm to implement their functionality. The helm-controller also imports
`github.com/fluxcd/pkg/chartutil`, which is in the Git repository pkg/.

In order to implement support for Helm 4, I need to make an exhaustive
list of all the behaviors that changed from Helm 3 to Helm 4 that are
relevant for the helm-controller. Then, I need to identify all the
places in the helm-controller codebase where those behaviors are
implemented, and modify the code to support both Helm 3 and Helm 4
behaviors, depending on the Chart API version of the chart and the
opt-in mechanism.

All the Go code involved in this task will be checked out in the
local filesystem after you initialize the Git submodules. I want
you to read and understand all the code if necessary to give me
a comprehensive and exhaustive list of the behaviors that changed
from Helm 3 to Helm 4 that are relevant for helm-controller,
source-controller and pkg/chartutil. Most importantly, some of
these behaviors may not yet have opt-in/opt-out mechanisms between
the behaviors of Helm 3 and Helm 4, so I want you to identify
all such places in the codebase as well and point them out in
the comprehensive report. I will need to work with the Helm
maintainers to implement the necessary opt-in/opt-out mechanisms
in Helm itself if they are not already present in order to
implement the support for Helm 4 in Flux.

I want you to output the report in a markdown file in this repository,
please push it to a branch at the end.

Please take your time, this is an extremely complex task.
