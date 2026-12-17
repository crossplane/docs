---
weight: 50
title: CLI Overview
description: "Documentation for the Crossplane command-line interface"
cascade:
    version: "1.20"
---

The Crossplane CLI helps simplify some development and administration aspects of
Crossplane.

The Crossplane CLI includes:
* tools to build, install, update and push Crossplane Packages
* standalone Composition Function testing and rendering without the need to access a Kubernetes cluster running Crossplane
* troubleshoot Crossplane Compositions, Composite Resources and Managed Resources

## Installing the CLI

The Crossplane CLI is a single standalone binary with no external dependencies.

{{<hint "note" >}}
Install the Crossplane CLI on a user's computer. 

Most Crossplane CLI commands are independent of Kubernetes and 
don't require access to a Crossplane pod.
{{< /hint >}} 

To download the latest version for your CPU architecture with the Crossplane
install script.

```shell
curl -sL "https://raw.githubusercontent.com/crossplane/crossplane/main/install.sh" | sh
```

[The script](https://raw.githubusercontent.com/crossplane/crossplane/main/install.sh)
detects your CPU architecture and downloads the latest stable release.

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
https://releases.crossplane.io/stable/current/bin

If you prefer to download a compressed file from the Crossplane releases
repository, they're available at
https://releases.crossplane.io/stable/current/bundle

{{<hint "important" >}}
<!-- vale write-good.Passive = NO -->
The CLI is named `crank` in the release repository. Download this file. 
<!-- vale write-good.Passive = YES -->

The `crossplane` binary is the Kubernetes Crossplane pod image.
{{< /hint >}}

Move the binary to a location in your `$PATH`, for example `/usr/local/bin`.
{{< /expand >}}

### Download other CLI versions

Download different Crossplane CLI versions or different release branches with
the `XP_CHANNEL` and `XP_VERSION` environmental variables. 

By default the CLI installs from the `XP_CHANNEL` named `stable` and the 
`XP_VERSION` of `current`, matching the most recent stable release.

For example, to install CLI version `v1.14.0` add `XP_VERSION=v1.14.0` to the 
download script curl command:  

`curl -sL "https://raw.githubusercontent.com/crossplane/crossplane/main/install.sh" | XP_VERSION=v1.14.0 sh`

## Installing shell autocompletions

The Crossplane CLI supports shell autocompletions for `bash`, `zsh` and `fish`.
You can install the autocompletions with the `completions` command by adding it to
your shell's configuration file.

```shell
source <(crossplane completions)
```

{{<hint "note" >}}
The `completions` command generates the autocompletions for your default shell.
To install the autocompletions for a different shell, you have to configure the
Crossplane CLI as the completer manually.
{{< /hint >}}
