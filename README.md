![Kubent (Kube-No-Trouble) logo](./docs/imgs/kubent-logo.svg)

__*Easily check your clusters for use of deprecated APIs*__

[![Build status](https://img.shields.io/github/actions/workflow/status/rovangju/kube-no-trouble/main.yaml?branch=master&label=build)](https://github.com/rovangju/kube-no-trouble/actions/workflows/main.yaml)
[![Latest release](https://img.shields.io/github/v/release/rovangju/kube-no-trouble)](https://github.com/rovangju/kube-no-trouble/releases/latest)

> **Note:** This is a personal fork of the original [doitintl/kube-no-trouble](https://github.com/doitintl/kube-no-trouble).
> Many thanks to the original creators and maintainers for building such a widely useful tool — the upstream project is no
> longer actively maintained, so this fork carries the work forward.

Kubernetes continuously deprecates and removes API versions[1], and workloads
that keep using them break on cluster upgrades.

*Kube No Trouble (__`kubent`__)* is a simple tool to check whether you're using
any of these API versions in your cluster and therefore should upgrade your
workloads first, before upgrading your Kubernetes cluster.

This tool will be able to detect deprecated APIs depending on how you deploy
your resources, as we need the original manifest to be stored somewhere. In
particular following tools are supported:
- **file**    - local manifests in YAML or JSON
- **kubectl** - uses the `kubectl.kubernetes.io/last-applied-configuration` annotation
- **Helm v3** - uses Helm manifests stored as Secrets or ConfigMaps directly in individual namespaces

[1]: https://kubernetes.io/blog/2019/07/18/api-deprecations-in-1-16/

**Additional resources:**
- Blog post on K8s deprecated APIs and introduction of kubent: [Kubernetes: Deprecated APIs aka Introducing Kube-No-Trouble][2]

[2]: https://stepan.wtf/kubernetes-deprecated-apis-introducing-kubent/

## Supported Versions

`kubent` targets the latest official Kubernetes release and the five minor
versions that precede it — e.g. with 1.37 current, the supported range is
**1.32 → 1.37**.

This is a goal (best effort), not a guarantee. Detection rules, fixtures,
tests, and CI coverage for versions outside that window are removed as new
Kubernetes releases land — use an older `kubent` release if you need to scan
clusters pinned further back.

## Install

Run the following command in your terminal to install `kubent` using a shell script:

```sh
sh -c "$(curl -sSL https://raw.githubusercontent.com/rovangju/kube-no-trouble/master/scripts/install.sh)"
```

*(Unless specified the script will download latest version and unpack to `/usr/local/bin/`).*

> Note: Do not run random scripts from strangers on the internet. Read what the above script does first.

### Manual Installation

You can download the
[latest release](https://github.com/rovangju/kube-no-trouble/releases/latest)
for your cpu architectures and operating system. You can then place it on your path.

We currently maintain, the following operating systems and cpu architectures:

- Linux amd64
- Linux arm64
- Darwin amd64
- Darwin arm64
- Windows amd64

*Historically Windows on arm, has not received the best support. If this changes we may add it.*

## Usage

Configure Kubectl's current context to point to your cluster, `kubent` will
look for the kube `.config` file in standard locations (you can point it to custom
location using the `-k` switch).

**`kubent`** will collect resources from your cluster and report on found issues.

*Please note that you need to have sufficient permissions to read Secrets in the
cluster in order to use `Helm*` collectors.*

```sh
$./kubent
6:25PM INF >>> Kube No Trouble `kubent` <<<
6:25PM INF Initializing collectors and retrieving data
6:25PM INF Retrieved 103 resources from collector name=Cluster
6:25PM INF Retrieved 0 resources from collector name="Helm v3"
6:25PM INF Loaded ruleset name=deprecated-1-32.rego
6:25PM INF Loaded ruleset name=deprecated-1-36.rego
__________________________________________________________________________________________
>>> 1.32 Deprecated APIs <<<
------------------------------------------------------------------------------------------
KIND                      NAMESPACE   NAME                API_VERSION
FlowSchema                default     my-flowschema       flowcontrol.apiserver.k8s.io/v1beta3
PriorityLevelConfiguration default   my-priority-config  flowcontrol.apiserver.k8s.io/v1beta3
__________________________________________________________________________________________
>>> 1.36 Deprecated APIs <<<
------------------------------------------------------------------------------------------
KIND     NAMESPACE   NAME             API_VERSION
Service  default     external-svc     v1 (spec.externalIPs)
```

### Arguments

You can list all the configuration options available using `--help` switch:
```sh
$./kubent -h
Usage of ./kubent:
  -A, --additional-annotation strings   additional annotations that should be checked to determine the last applied config
  -a, --additional-kind strings         additional kinds of resources to report in Kind.version.group.com format
  -c, --cluster                         enable Cluster collector (default true)
  -x, --context string                  kubeconfig context
  -e, --exit-error                      exit with non-zero code when issues are found
  -f, --filename strings                manifests to check, use - for stdin
      --helm3                           enable Helm v3 collector (default true)
  -k, --kubeconfig string               path to the kubeconfig file
  -l, --log-level string                set log level (trace, debug, info, warn, error, fatal, panic, disabled) (default "info")
  -o, --output string                   output format - [text|json|csv] (default "text")
  -O, --output-file string        output file, use - for stdout (default "-")
  -t, --target-version string           target K8s version in SemVer format (autodetected by default)
  -v, --version                         prints the version of kubent and exits
```
- *`--additional-annotation`*
  Check additional annotations for the last applied configuration. This can be useful if a resource was applied
  with a tool other than kubectl. The flag can be used multiple times.

- *`-a, --additional-kind`*
  Tells `kubent` to flag additional custom resources when found in the specified version. The flag can be used multiple
  times. The expected format is full *Kind.version.group.com* form - e.g. `-a ManagedCertificate.v1.networking.gke.io`.

- *`-x, --context`*
  Select context from kubeconfig file (`current-context` from the file is used by default).

- *`-k, --kubeconfig`*
  Path to kubeconfig file to use. This takes precedence over `KUBECONFIG` environment variable, which is also supported
  and can contain multiple paths, and default `~/.kube/config`.

- *`-t, --target-version`*
  `kubent` will try to detect K8S cluster version and display only relevant findings. This flag allows to override this
  version for scenarios like use in CI with the file collector only, when detection from an actual cluster is not possible.
  Expected format is `major.minor[.patch]`, e.g. `1.32` or `1.32.4`.

### Use in CI

#### Exit codes

`kubent` will by default return `0` exit code if the program succeeds, even if
it finds deprecated resources, and non-zero exit code if there is an error
during runtime. Because all info output goes to stderr, it's easy to check in
shell if any issues were found:

```shell
test -z "$(kubent)"                 # if stdout output is empty, means no issues were found
                                    # equivalent to [ -z "$(kubent)" ]
```

It's actually better so split this into two steps, in order to differentiate
between runtime error and found issues:

```shell
if ! OUTPUT="$(kubent)"; then       # check for non-zero return code first
  echo "kubent failed to run!"
elif [ -n "${OUTPUT}" ]; then       # check for empty stdout
  echo "Deprecated resources found"
fi
```

You can also use `--exit-error` (`-e`) flag, which will make kubent to exit
with non-zero return code (`200`) in case any issues are found.

Alternatively, use the json output and smth. like `jq` to check if the result is
empty:

```
kubent -o json | jq -e 'length == 0'
```

#### Scanning all files in directory

If you want to scan all files in a given directory, you can use the following
shell snippet:

```shell
FILES=($(ls *.yaml)); kubent ${FILES[@]/#/-f} --helm3=false -c=false
```

## Development

The simplest way to build `kubent` is:

```sh
# Clone the repository
git clone https://github.com/rovangju/kube-no-trouble.git
cd kube-no-trouble/
# Build
go build -o bin/kubent ./...
```

Otherwise there's `Makefile`
```sh
$ make
make
all                            Clean, build and pack
help                           Prints list of tasks
build                          Build binary
generate                       Go generate
release-artifacts              Create release artifacts
clean                          Clean build artifacts
```

## Issues and Contributions

Please open any issues and/or PRs against github.com/rovangju/kube-no-trouble repository. See our [contribution guide](.github/CONTRIBUTING.md) for more details
