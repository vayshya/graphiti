# Setup Socket Firewall

This composite action selects a Socket Firewall edition and routes supported
package-manager commands through it in subsequent Bash steps.

## Mode selection

Set the repository Actions variable `SOCKET_FIREWALL_MODE`:

| Value | Behavior | API key |
| --- | --- | --- |
| `free` (default) | Socket Firewall Free protects public package downloads. | Not required |
| `enterprise` | Enterprise policies, custom registries, and additional ecosystems. | Required as `SOCKET_API_KEY` |
| `disabled` | Direct package-manager access without Socket Firewall. | Not required |

Unset `SOCKET_FIREWALL_MODE` defaults to `free`. Enterprise fails explicitly if
the key is missing; it never silently downgrades. The pinned Socket Action
installs the binary and verifies its checksum. Its `shims` feature is disabled
because this wrapper configures Bash functions through `BASH_ENV`, which keeps
the interception working when later setup steps change `PATH`.

## Supported package managers

Free routes npm, Yarn, pnpm, pip, pip3, uv, and Cargo for public registries.
It blocks confirmed malicious packages, while AI-detected potential threats
produce warnings. Free does not support private/custom registries, configurable
organization policy, or Go, Java, Ruby, and .NET package managers.

Enterprise also routes Go, Maven, Gradle, RubyGems, Bundler, and .NET. It adds
the configured passthrough hosts used by Graphiti and applies the organization's
Socket policies.

Call the action after checkout and before the first dependency operation:

```yaml
- name: Setup Socket Firewall
  uses: ./.github/actions/setup-socket-firewall
  with:
    mode: ${{ vars.SOCKET_FIREWALL_MODE || 'free' }}
    socket-api-key: ${{ secrets.SOCKET_API_KEY }}
```

The pinned Socket Action `v1.4.0` resolves its default `latest` request to
its checksum-pinned `v1.16.1` binaries. Its version input takes `1.16.1`
without the leading `v`; the Docker build arguments use the release tag `v1.16.1`. `UV_NO_CACHE=1` is exported in Free and Enterprise modes
so uv does not satisfy package requests from a local cache that the firewall
cannot inspect.

## Docker builds

The root and MCP Dockerfiles accept `SOCKET_FIREWALL_MODE` and
`SOCKET_FIREWALL_VERSION` build arguments. They download the matching Free or Enterprise binary and verify its SHA-256
checksum against the values pinned in the official Socket Action `v1.4.0` source. The API key is passed only as
an optional BuildKit secret and is required only in Enterprise mode.
`SOCKET_SCAN_ID` invalidates the dependency-install layer in release builds.
