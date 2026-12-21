---
weight: 50
title: CLI Overview
description: "Command-line tools for Crossplane development"
cascade:
    version: "master"
---

The Crossplane CLI helps simplify some development and administration aspects of
Crossplane.

The Crossplane CLI includes commands for:

* building, installing, updating and pushing Crossplane Packages
* building platforms using [Crossplane Projects]({{<ref "get-started/get-started-with-control-plane-projects">}})
* testing and rendering standalone Composition Functions without the need to
  access a Kubernetes cluster running Crossplane
* troubleshooting Crossplane Compositions, Composite Resources and Managed
  Resources

## Crossplane Projects (DevEx)

The Crossplane CLI includes a suite of developer experience commands for
building, testing, and managing Crossplane Projects. Use `crossplane project
init` to scaffold a new project, `crossplane xrd generate` and `crossplane
composition generate` to create API definitions and compositions, and
`crossplane function generate` to add composition functions in Go, Python,
KCL, or templated YAML.

See the [Get Started with Control Plane Projects]({{<ref
"get-started/get-started-with-control-plane-projects">}}) guide for a complete
tutorial.

## Installing the CLI

The Crossplane CLI is a single standalone binary with no external
dependencies. Some commands, such as `crossplane composition render` and
`crossplane project build`, do require a Docker compatible container runtime.

{{<hint "note" >}}
Install the Crossplane CLI on a user's computer.

Most Crossplane CLI commands are independent of Kubernetes and
don't require access to a Crossplane pod.
{{< /hint >}}

You can download the latest version using the install script:

```shell
curl -sfL "https://cli.crossplane.io/install.sh" | sh
```

[The script](https://raw.githubusercontent.com/crossplane/cli/main/install.sh)
detects your operating system and CPU architecture and downloads the appropriate
binary to the current directory. Note that it doesn't attempt to place the
binary in your shell's `$PATH`, so you may want to move it.

### Download the compressed file instead of the binary

You can ask the install script to download and unpack the compressed file
instead of the binary, which should save some bandwidth. Below is an example on
how to do that:

```shell
curl -sfL "https://cli.crossplane.io/install.sh" | COMPRESSED=True sh
```

### Verify the checksum of the download

Each binary and compressed file has a checksum file next to it. You can ask the
install script to download them and verify the SHA-256 checksum of the download
by setting `VERIFY_SHA=True`. The script stops with an error if the checksum
doesn't match. Below is an example on how to do that:

```shell
curl -sfL "https://cli.crossplane.io/install.sh" | VERIFY_SHA=True sh
```

You can combine it with `COMPRESSED=True`. The script verifies the compressed
file, unpacks it, and then verifies the binary it contained:

```shell
curl -sfL "https://cli.crossplane.io/install.sh" | COMPRESSED=True VERIFY_SHA=True sh
```

The script needs either `sha256sum` or `shasum` installed to verify checksums.

{{<expand "Manually install the Crossplane CLI" >}}

If you don't want to run shell script you can manually download a binary from
the Crossplane releases repository at
https://cli.crossplane.io/stable/current/bin

If you prefer to download a compressed file from the Crossplane releases
repository, they're available at
https://cli.crossplane.io/stable/current/bundle

Move the binary to a location in your `$PATH`, for example `/usr/local/bin`.
{{< /expand >}}

### Download other CLI versions

You can download different Crossplane CLI versions or different release branches
with the `XP_CHANNEL` and `XP_VERSION` environmental variables.

By default the CLI installs from the `XP_CHANNEL` named `stable` and the
`XP_VERSION` of `current`, matching the most recent stable release.

For example, to install CLI version `v2.3.0` add `XP_VERSION=v2.3.0` to the
download script curl command:

```shell
curl -sfL "https://cli.crossplane.io/install.sh" | XP_VERSION=v2.3.0 sh
```

To install the latest build from the `main` branch, use the `master` channel by
adding `XP_CHANNEL=master`:

```shell
curl -sfL "https://cli.crossplane.io/install.sh" | XP_CHANNEL=master sh
```
