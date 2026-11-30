<p align="center">
  <img src="assets/icon.svg" width="96" alt="workstation icon">
</p>

<h1 align="center">workstation</h1>

<p align="center">
  <img src="https://github.com/ChandlerTayek/workstation/actions/workflows/lint.yml/badge.svg" alt="lint">
</p>

My development environment for platform engineering on Ubuntu (WSL) and macOS: shell configuration, pinned CLI tools, and VS Code setup, installable on a new machine with one command. 🚀

## 📦 What's included

**🐚 Shell (`bash/`)**: a stock Ubuntu `.bashrc` that loads small topic files from `~/.bashrc.d/`:

| File | Highlights |
|---|---|
| `00-tools.sh` | fzf (Ctrl+R fuzzy history), direnv, mise |
| `aws.sh` | Profile picker, SSO login, color-coded prompt (red for prod), ECR login, SSO expiry check |
| `k8s.sh` | `k` alias, completions, EKS kubeconfig helper, context and namespace pickers |
| `terraform.sh` | Shared provider cache, `tfcheck` (fmt, validate, tflint), `tfp`/`tfa` with a prod apply guard |
| `git.sh` | Short aliases, branch picker, merged-branch cleanup, GitHub Actions watcher |
| `jira.sh` | Atlassian CLI token expiry reminder and guided renewal |
| `help.sh` | `mycmds`, a searchable list of every custom command |

**🧰 Tools (`mise/config.toml`)**, pinned globally and switchable per project:

| Area | Tools |
|---|---|
| Kubernetes | kubectl, helm, flux, kubeconform |
| Infrastructure | terraform, tflint |
| Go | go, golangci-lint |
| Linting | shellcheck, hadolint, actionlint, zizmor |
| Utilities | task, yq |

**🧩 VS Code (`vscode/`)**: extension lists for the WSL and Windows sides, plus reference settings.

## ⚡ Install

```bash
git clone https://github.com/ChandlerTayek/workstation.git ~/projects/workstation
cd ~/projects/workstation
./install.sh
```

The installer links the config files into your home folder, installs apt packages (direnv, gh, trivy, acli), the AWS CLI, mise and its tools, fzf, and the WSL side VS Code extensions. It also adds mise's shims to your `PATH` in `~/.profile`, so editors and other background programs can find the mise tools. It's safe to re-run: tools already present are skipped and correct links are left alone. Don't move the repo after installing, since the symlinks point to its path.

> 🍎 **On macOS**, the installer uses Homebrew instead (installing it first if needed). It also installs a modern bash and makes it your login shell, links `~/.bash_profile` so Terminal loads `~/.bashrc`, and puts the GNU versions of `date`, `ls`, `xargs`, and `grep` ahead of the BSD ones so the shell config behaves the same as on Linux. Quit and reopen Terminal afterwards.

> 🛟 **Existing files are backed up, not deleted.** If a file like `~/.bashrc` already exists, it's renamed to `~/.bashrc.bak.<timestamp>` before the link is created. At the end, the installer lists every backup and asks whether to delete them. The default is no, so compare them first with `diff` if you're unsure.

## ✅ After installing

1. Fill in `~/.bashrc.local` (created from `bash/bashrc.local.example`). This holds anything machine or company specific, like your SSO session name and Jira site, and is never committed.
2. Create AWS profiles with `aws configure sso`.
3. Run `source ~/.bashrc`, or open a new terminal.
4. On Windows, install the extensions listed in `vscode/extensions-windows.txt`.

## 🔗 How it works

The real files live in this repo, and your home folder holds symlinks to them. Editing `~/.bashrc.d/aws.sh` edits the copy here, so `git diff` shows every change and `git commit` saves it.

🔒 Kept out of the repo on purpose: `~/.bashrc.local`, `~/.aws/`, `~/.kube/`, and any `.envrc` files. Those contain account names, profiles, and cluster details that belong to a specific machine or employer.

## 🛠️ Commands

All commands that take an optional name open an fzf picker when you leave the name off.

### ☁️ AWS (`aws.sh`)

| Command | Does |
|---|---|
| `awsl` | Log in to AWS SSO (once a day) |
| `awsp [profile]` | Switch AWS profile: `awsp <name>`, or pick with fzf |
| `awsx` | Clear the active AWS profile and credentials |
| `awswho` | Show the current AWS account and role |
| `awsr <region>` | Switch AWS region: `awsr <region>` |
| `ecrlogin` | Log Docker into ECR for the current account |

### ☸️ Kubernetes (`k8s.sh`)

| Command | Does |
|---|---|
| `k` | Short for kubectl |
| `ekscfg <cluster>` | Add an EKS cluster to kubeconfig: `ekscfg <cluster>` |
| `kctx [context]` | Switch kube context: `kctx <name>`, or pick with fzf |
| `kns [namespace]` | Switch namespace: `kns <name>`, or pick with fzf |
| `kgp` | List pods in the current namespace |
| `kl <pod>` | Follow a pod's logs: `kl <pod>` |

### 🏗️ Terraform (`terraform.sh`)

| Command | Does |
|---|---|
| `tf` | Short for terraform |
| `tfcheck` | Format, validate, and lint this directory |
| `tfp [args]` | Plan to a tfplan file for review |
| `tfa` | Apply tfplan (asks to confirm on prod) 🚨 |

### 🌿 Git and GitHub (`git.sh`)

| Command | Does |
|---|---|
| `gs` | Show short git status with branch info |
| `gl` | Show a compact graph of the last 20 commits |
| `gd` | Show unstaged changes |
| `gco [branch]` | Switch branch: `gco <branch>`, or pick with fzf |
| `gclean` | Delete local branches already merged 🧹 |
| `ghw` | Watch the latest Actions run for this branch 👀 |

### 🎫 Jira (`jira.sh`)

| Command | Does |
|---|---|
| `jirarenew` | Create and save a new Atlassian CLI token |

### 🔎 Help (`help.sh`)

| Command | Does |
|---|---|
| `mycmds` | List my custom commands with descriptions |

Every command carries its description as a trailing comment on its definition line, and `mycmds` reads those comments, so this table and the terminal stay in sync. Pipe it through fzf to search: `mycmds | fzf`.

### ⌨️ Keyboard shortcuts (fzf)

| Keys | Does |
|---|---|
| Ctrl+R | Fuzzy search your shell history |
| Ctrl+T | Insert a file path into the current command |
| Alt+C | Jump into a subfolder |

## 🤖 Automatic behavior

These need no command:

- 🎨 **Prompt shows the active AWS profile**, yellow normally and red when the name contains `prod`.
- 🔑 **SSO check at startup** warns when your AWS session has expired. It makes at most one quick network call per hour.
- ⏰ **Jira token reminder** warns at startup once the token is within 7 days of expiring.
- 📂 **direnv** loads a folder's `.envrc` when you `cd` into it and unloads it when you leave, which makes it easy to set `AWS_PROFILE` per project.
- 🔀 **mise** switches tool versions per project based on that project's `mise.toml`.
- 💾 **Terraform provider cache** downloads each provider once and reuses it across every project.

## ⚙️ Local settings

`~/.bashrc.local` holds the values that differ per machine or employer:

| Variable | Used by |
|---|---|
| `AWS_SSO_SESSION` | `awsl`, the `sso-session` name from `~/.aws/config` |
| `AWS_SSO_CHECK_PROFILE` | The startup SSO check; any profile that uses that session |
| `ACLI_SITE` | `jirarenew`, your site such as `yoursite.atlassian.net` |
| `ACLI_EMAIL` | `jirarenew`, your Atlassian login email |

## 📄 License

MIT
