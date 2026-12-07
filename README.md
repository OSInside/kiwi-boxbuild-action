# KIWI boxbuild action

A GitHub action to build an image with
[KIWI](https://github.com/OSInside/kiwi) in a self-contained virtual
machine, a box, the same way as the `kiwi-boxbuild` command.

The action starts the KIWI boxbuild runtime container with `podman`.
The runtime container provides KIWI and QEMU and builds the image in a
box. Only the box cache, the image description and the target directory
are shared with the container and the box.

See the
[KIWI documentation](https://osinside.github.io/kiwi/build_methods/build_with_runtime_container.html)
for details about the boxbuild runtime container.

## Requirements

The runner needs `podman` and KVM. The Linux runners provided by GitHub,
e.g `ubuntu-latest`, offer both, nothing else has to be installed. The
action makes `/dev/kvm` accessible to the runner user, which requires
`sudo`.

The box must be provided for the architecture of the runner.

## Usage

The following workflow builds the image description in the `image`
directory of a repository and uploads the build results:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: OSInside/kiwi-boxbuild-action@v1
        with:
          description: image
          profile: Virtual
          box-memory: 6G
      - uses: actions/upload-artifact@v7
        with:
          name: image
          path: kiwi-result
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `description` | Path to the KIWI image description directory, required | |
| `target-dir` | Directory for the build results | `kiwi-result` |
| `box` | Name of the box to build in, see `kiwi-ng system boxbuild --list-boxes` | `universal` |
| `profile` | Comma separated list of image description profiles, passed as `--profile` | |
| `type` | Image type to build, passed as `--type` | |
| `box-memory` | Memory of the box, e.g `6G`. The default of the box, 8G, exceeds the memory of some runners | |
| `box-smp-cpus` | Number of CPUs of the box | |
| `boxbuild-options` | Further options for `kiwi-ng system boxbuild`, e.g `--kiwi-git https://github.com/OSInside/kiwi/tree/main` to build with KIWI from a git branch | |
| `build-options` | Further options for the `kiwi-ng system build` command in the box, e.g `--set-repo https://mirrors.fedoraproject.org/metalink?repo=rawhide&arch=x86_64,,,,,,,,,,metalink` | |
| `runtime-container` | Runtime container providing `kiwi-ng` and the boxbuild tools | `registry.opensuse.org/virtualization/appliances/selfcontained/runtime/images/boxbuild:latest` |
| `cache-boxes` | Keep the downloaded box files in the GitHub actions cache. The cache is renewed weekly, KIWI checks the box for updates in any case | `true` |

## Outputs

| Output | Description |
|--------|-------------|
| `target-dir` | Absolute path of the directory with the build results |

## Build result

The step fails if the build in the box fails, or if the box did not run
at all, for example because it could not be started. The build log of
the box is shown in the workflow log and kept as `result.log` in the
target directory.

## Versioning

The action follows [semantic versioning](https://semver.org). Each
release is tagged `vMAJOR.MINOR.PATCH`, e.g `v1.0.0`. The major version
tag, e.g `v1`, points to the latest release of that major version. Refer
to the major version tag to get the compatible updates, or to the commit
of a release to always use the same release.

A new major version is released for changes which are incompatible for
users of the action, e.g a removed or renamed input. The minor version is
increased for new features and the patch version for fixes.

## Release

A release is made from the GitHub web interface:

1. Open `action.yml` on the main branch and click **Draft a release**.
2. Select **Publish this Action to the GitHub Marketplace**.
3. Create a new tag `vMAJOR.MINOR.PATCH` on main, e.g `v1.0.1`.
4. Enter the release title and notes and click **Publish release**.

When the release is published, the `Release` workflow moves the major
version tag, e.g `v1`, to the release.

## License

The action is licensed under the GNU General Public License v3.0 or
later (GPL-3.0-or-later), see [LICENSE](LICENSE).
