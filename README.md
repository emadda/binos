# ⚯ Binos

[binos.enzom.dev](https://binos.enzom.dev)

Read and write SQLite database files wherever they are in the world.

Binos (short for binoculars) is a lightweight web based GUI that leverages browser native tabs and makes every database, table and query URL addressable.

Tailscale establishes encrypted peer-to-peer connections between your browser and remote machines.

Only authenticated users on your tailnet can access the HTTPS URLs that Tailscale creates.

Manage user access with your tailnet policy and passkeys.


You can install Binos on any server or device that has SQLite databases on it. It will recursively scan the configured
directories and allow you to read and write any of those files.

Binos embeds its own Tailscale client, so you can run it on any machine without installing Tailscale or changing network or firewall settings. It only requires your existing outbound internet connection.


Note: This repository is for [issues](https://github.com/emadda/binos/issues)
and [releases](https://github.com/emadda/binos/releases) only.

# What is special about Binos

- Makes developing and inspecting remote SQLite databases much easier, especially on servers with nested directories of
  SQLite files or on networks with many devices.
- It is built with Golang.
	- Single binary.
	- No dependencies needed.
	- Scalable to many cores.
	- Bit for bit reproducible from source code.
	- Type checked and native machine code.
	- You can run it as a daemon or as a terminal CLI that you quit when no longer using it.
- Fast web UI
	- Lightweight web UI opens result pages quickly and allows leveraging Chrome's native tab UI.
	- Most things are URL addressable.
	- Passkeys protect your user accounts.
	- One passkey can sign you in to all of your Binos servers on the tailnet (they share the tailnet RPID).
- Tailscale.
	- The tailscale client is built into the binary (no need to install on the OS or modify VPN settings).
	- Prevents internet traffic to your server.
	- Finds the fastest peer to peer route to reduce latency.
		- Every Binos node serves its own web UI and is standalone.
		- For your own machine, latency will be under 10ms between the server and client which keeps the web UI snappy.
	- No need to configure inbound firewall rules.
- Features
	- String and fuzzy search over all rows.
	- Watch queries.
	- Deep foreign key support.
		- Diagramming, error reporting for writes.
- An LLM can use the `binos` CLI to create URLs.
	- Interact with codex or Claude from your terminal and open Binos links on your desktop.
    - Processes can read and write to SQLite files anywhere on the filesystem, your LLM can create queries and give you the URLs for inspection/export to Excel.
    - SQLite can be used as an alternative to Excel/CSV for tabular datasets: the LLM just writes its analysis to SQLite and shares the Binos link.
    - SQLite is well suited to LLM usage.
        - Allows querying a subset of data to avoid spending tokens.
        - The query language allows creating any dataset.
        - The relational model is particularly well suited to changes in data structure over time and modeling complex relations.
        - SQLite has libraries for all languages the LLM might want to use.
        - Lower overhead than a client-server SQL DB.
        - There is a lot of training data on SQL.



# Install: macOS

Download from Terminal to avoid the [quarantine flag](https://developer.apple.com/forums/thread/706442) that browser
downloads can carry.

```sh
tag=v1.0.24
arch="$(uname -m)"
case "$arch" in
    x86_64) arch=amd64 ;;
esac
release_url="https://github.com/emadda/binos/releases/download/$tag"
curl -fL -o binos "$release_url/binos_${tag}_macos_${arch}" &&
    chmod +x ./binos &&
    ./binos install cli
```

# Install: Linux

```sh
tag=v1.0.24
arch="$(uname -m)"
case "$arch" in
    x86_64) arch=amd64 ;;
    aarch64) arch=arm64 ;;
esac
release_url="https://github.com/emadda/binos/releases/download/$tag"
curl -fL -o binos "$release_url/binos_${tag}_linux_${arch}" &&
    chmod +x ./binos &&
    ./binos install cli
```

To update Binos, run the same download and install steps. A running server uses the new binary after it restarts.

# Install: Windows

Run in PowerShell:

```powershell
$release = Invoke-RestMethod 'https://api.github.com/repos/emadda/binos/releases/latest'
$arch = switch ([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture) {
    X64   { 'amd64' }
    Arm64 { 'arm64' }
    default { throw "Unsupported Windows architecture: $_" }
}
$name = "binos_$($release.tag_name)_windows_${arch}.exe"
$asset = $release.assets | Where-Object name -eq $name
if (!$asset) { throw "Release $($release.tag_name) does not include $name." }
curl.exe -fL -o binos.exe $asset.browser_download_url
if ($LASTEXITCODE -eq 0) { .\binos.exe install cli }
```

The installer copies it to `%LOCALAPPDATA%\Programs\Binos\binos.exe` and adds that folder to your user PATH for future logins. To use it immediately:

```powershell
$env:Path += ";$env:LOCALAPPDATA\Programs\Binos"
binos add --dir 'C:\Data'
binos server
```

# Run Binos

Run these commands as the account that should have access to the SQLite directories. Set up your
[tailnet policy](#tailnet-policy) before enrolling Binos.

## Config

```sh
# Adds the directory to Binos's config.json.
binos add --dir /path/to/databases
```

This is the directory that will be watched for SQLite files recursively.

## Run in the terminal

```
binos server
```

Serves a tailnet wide HTTPS URL serving the Binos SQL web GUI.

The process is listed as a "machine" on your tailnet, and allows all other machines on your tailnet to contact it with the right [policy rules](#tailnet-policy).

Press Ctrl-C to stop it.

## Run as a background service

Start the Binos server in the background and keep it running after reboots.

```sh
binos tailscale enroll
binos server start_on_boot
binos server status
```

Linux uses systemd to start at boot.

The macOS LaunchAgent starts at login.

On Windows, enroll from the intended service account, then run `binos server start_on_boot` in an elevated terminal. The Windows Service Control Manager needs that account’s password and the “Log on as a service” right. An administrator installing for another user must supply `--user DOMAIN\name --config_dir "C:\path to that account’s Binos state"`. Run administrative Binos CLI commands as the service account to use its private named pipe.

`binos server status` reports whether the service is installed, running, and set to start automatically, and where to
find its logs.

Run `binos server uninstall` to remove the service and keep your data.

Enable MagicDNS and HTTPS certificates in your tailnet and allow clients to reach the Binos node on TCP 443.

You are asked for the tailnet node name on installation. You can also set `tsnet.hostname` in `config.json` before enrolling.

# Tailnet policy

Binos will request `tag:binos` at enrollment.

You need to explicitly allow traffic to TCP port 443 which serves the Binos HTTPS web UI.

Note: The first HTTPS load may take a minute or so to provision a TLS certificate. 

Merge the relevant `tagOwners` and `grants` into your
[tailnet policy](https://console.tailscale.com/admin/acls/file).

```json5
{
	"tagOwners": {
		"tag:binos": ["autogroup:admin"],
	},
	"grants": [
		// Allow your dev machine to contact any Binos node on port 443 (HTTPS TLS).
		// This is for the web UI.
		{
			"src": ["tag:my-dev-machine"],
			"dst": ["tag:binos"],
			"ip": ["tcp:443"],
		},
		// Allows ping between nodes for discovery to allow listing nodes.
		// - No database state is shared between nodes, every node just lists its own local SQLite databases.
		{
			"src": ["tag:binos"],
			"dst": ["tag:binos"],
			"ip": ["icmp:*"]
		}
	]
}
```

When the Binos web UI first loads it will create a passkey for you. You will add this passkey public key to the tailnet policy too. That same passkey will work on every Binos server instance on your tailnet (they share the same RPID).

# Sandboxing

Because Binos has a Tailscale client embedded it typically can run in any sandbox environment without complicated networking or firewall configuration.

It typically only requires working DNS, outbound TCP port 443, and outbound UDP.

For example you can run Binos in a docker container and mount the needed directories to isolate its process. Ensure you also mount its config state directory so it can restart with the configured tailnet ID. `binos info` reveals the directories for your installation. 



# Verification

You can use the [GitHub CLI](https://cli.github.com/) to check the installed binary against the immutable GitHub
release. Ensure the tag matches your version (`binos version`).

```sh
gh release verify-asset "${tag:-v1.0.24}" /usr/local/bin/binos --repo emadda/binos
```
