# Running the stack in a Lima VM

How to run the local web stack (`make dev`) inside a [Lima](https://lima-vm.io) virtual machine on macOS, instead of on Docker Desktop.

> **Snapshot as of 2026-10-27, tested with Lima 2.2.1 on Apple Silicon.** This is an unofficial recipe, not a supported setup, and it is not kept up to date. The maintained setup instructions are in the [Quick start](https://allenai.github.io/asta-autodiscovery/quickstart/).

## Why you might want this

On a Mac, Docker always runs containers inside a Linux VM; Lima lets you run that VM yourself. Compared with Docker Desktop, this setup:

- **Shares only the repository with the VM.** Docker Desktop's VM can see all of `/Users` by default. That matters because of how the stack launches runs: the API container holds the Docker socket so it can start a container per run, and whatever holds the socket can start a container that bind-mounts anything the VM can see. With only the repository shared, that reach stops at the repository. Containers still see only what they're given in either setup; this narrows what a compromised API container could reach, not what run containers see day to day.
- **Doesn't need Docker Desktop**, if you can't or don't want to use it.

It does **not** save you an install: Lima replaces Docker Desktop rather than removing the need for a VM. If Docker Desktop works for you, the Quick start is simpler.

## Steps

Install Lima:

```sh
brew install lima
```

Create and start a VM running rootful Docker, with only the repository mounted, writable. Replace the path with where your checkout lives:

```sh
limactl start --name=ad --vm-type=vz --mount-type=virtiofs --cpus=4 --memory=8 \
  --mount-only ~/src/asta-autodiscovery:w \
  template:docker-rootful
```

The first start downloads an Ubuntu image and installs Docker in it (about two minutes).

Create `.env` in the repository as the [Quick start](https://allenai.github.io/asta-autodiscovery/quickstart/#2-create-env-with-your-model) describes: the model and that provider's key, nothing else. For example:

```sh
AUTODISCOVERY_MODEL=openai/gpt-5.4-mini
OPENAI_API_KEY=sk-...
```

Open a shell in the VM and start the stack. The repository is mounted at the same path as on the Mac:

```sh
limactl shell ad
cd ~/src/asta-autodiscovery
sudo apt-get install -y make   # the VM image doesn't include it
make dev
```

The first `make dev` builds every image inside the VM (about four minutes). Then open **http://localhost:8080** on the Mac. Lima forwards the VM's ports to the Mac automatically.

## Notes

- **Use `docker-rootful`, not `docker`.** The plain `docker` template runs rootless Docker, which has no `/var/run/docker.sock`. The compose file mounts that socket into the API container so it can launch a container per run.
- **`--mount-only` replaces Lima's default mounts.** By default Lima shares your whole home directory, read-only. `--mount-only` shares just the repository. It must be writable because run data is kept in `./data`.
- **Run data stays on the Mac.** `./data` is an ordinary directory in your checkout; the VM and the run containers write to it through the shared mount. Only Docker's own state (images, build cache, volumes) lives on the VM's disk.
- **The VM can only see the repository.** `.env` must be a real file inside the repository, not a symlink to somewhere else, and credential files outside the repository (`~/.config/gcloud`, a GitHub Copilot token directory) aren't visible. Use API keys in `.env`, or add those directories to `--mount-only` as extra read-only entries (comma-separated, without `:w`).
- **Write a minimal `.env` rather than copying `.env.example` as-is.** Some example values are placeholders: a placeholder `GOOGLE_APPLICATION_CREDENTIALS` path makes compose fail to start the API, because it tries to bind-mount a file that doesn't exist. That's true with Docker Desktop too.
- **A recreated API container picks up `.env` changes; a restarted one doesn't.** After editing `.env`, run `docker compose up -d api` in the VM.
- **Stopping and cleaning up:** `limactl stop ad` stops the VM; `limactl delete ad` removes it along with its images, which the next `make dev` rebuilds. Run data in `./data` is unaffected either way.
