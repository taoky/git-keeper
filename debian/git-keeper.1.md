git-keeper 1 "December 2026" git-keeper "User Manual"
=====================================================

# NAME

git-keeper - Tracks specified git repos for sysadmins

# SYNOPSIS

**git-keeper** [-h] [--config CONFIG] [--parallel PARALLEL] [--version] {status | commit | update | vcs | ls | diff | motd | help} [<args>...]

# DESCRIPTION

git-keeper is a tool to help sysadmins track the status of specified git repositories on a server. It checks if the repositories are clean (no uncommitted changes) and if they are up-to-date with their remote counterparts.

git-keeper also provides an optional systemd service and timer, to help display status information in the message of the day (MOTD). This is useful for reminding sysadmins to clean and update their repositories.

# CONFIGURATION

Please make sure:

1. Users running git-keeper must either own the repositories or be authorized to run Git as the repository owners using sudo, doas or run0.
    - When invoked through sudo, doas or run0, git-keeper identifies the original user through environment variables set by these tools.
    - Non-interactive authentication is recommended, especially when operating on multiple repositories in parallel.
2. git-keeper skips pushing to HTTP(S) URLs to avoid interactive authentication. SSH deploy keys are recommended for repositories that require automatic pushes.
    - Read **EXAMPLE: SSH DEPLOY TRICKS** below for details, especially if you are using GitHub.
3. It's recommended to set up alias:

    ```bash
    alias gitkp="git-keeper vcs ."
    ```

    So you could use `gitkp` same as how you use `git` before.

By default, git-keeper reads `/etc/git-keeper.conf` followed by `~/.git-keeper.conf`.

For example, the system file can contain:

```ini
[repo_name]
path = /path/to/repo
```

If you need to specify a user to run git commands, you can add a `user` field. By default, git-keeper uses the owner of the specified folder, so usually you do not need to set this.

```ini
[repo_name]
path = /path/to/repo
user = someuser
```

For a personal setup, create `~/.git-keeper.conf` with entries such as:

```ini
[user]
email = alice@example.org

[dotfiles]
path = ~/dotfiles

[repo_name]
path = ~/repo
```

If both files exist, the personal `[repo_name]` replaces the entire system entry, including its `user` setting. Different names across files must resolve to different repository paths. Only the personal file reserves `[user]` for identity and expands `~/` in repository paths. Other relative paths use the current working directory.

The `motd` command and invocations through `sudo`, `doas` or `run0` default to the system file alone. Direct root logins load both files for ordinary commands. Use `git-keeper -c ~/.git-keeper.conf status` to select just the personal file. An explicit `-c FILE` selects only that file for repositories and settings, including for `motd`. Commit identity still comes from the original caller.

The optional `[.config]` section configures git-keeper itself. Personal options override system options individually.

```ini
[.config]
# Use sudo (default), doas or run0 to switch users.
# The MOTD service runs as root and uses runuser to switch users.
privilege-command = sudo
motd-template-dirty = /etc/git-keeper.d/motd-dirty.tmpl
motd-template-clean = /etc/git-keeper.d/motd-clean.tmpl
```

`privilege-command` supports `sudo`, `doas` and `run0`. `doas` and `run0` support is EXPERIMENTAL.

`/etc/git-keeper.d/motd-dirty.tmpl` and `/etc/git-keeper.d/motd-clean.tmpl` are templates that uses Python PEP 292 format (Simpler String Substitutions). `motd-template-dirty` uses `$table` variable and `motd-template-clean` does not use any variable.

The `commit` and `vcs` commands read your identity from `[user]` in `~/.git-keeper.conf`. If the email is missing, git-keeper checks your global Git configuration. If neither provides an email, git-keeper prompts for one and saves it in `~/.git-keeper.conf`. The name defaults to your username. Other commands do not prompt for an email.

The MOTD service and timer would only be enabled if `/etc/git-keeper.conf` exists.

# EXAMPLE: CHECK SYSTEM REPOS

As sysadmin, you could check system status with:

```bash
git-keeper status
```

For repos not clean, you could inspect changes with:

```bash
git-keeper diff repo_name
```

Then you could commit changes with:

```bash
git-keeper commit repo_name
```

Finally, you could update repos with:

```bash
git-keeper update repo_name
# or update all repos
git-keeper update
```

# EXAMPLE: OPERATE ON CURRENT REPO

git-keeper supports `.` as a special name to represent the current directory repo if it exists in config file:

```bash
git-keeper status .
git-keeper diff .
git-keeper commit .
git-keeper update .
```

Also, the `vcs` command allows you to run any git command on specified repos:

```bash
git-keeper vcs . diff HEAD~1 HEAD
```

# EXAMPLE: SSH DEPLOY TRICKS

For your information, you can create a deploy key for each repository with following steps:

1. Create a SSH key pair inside the `.git` directory of the repository.

    ```
    cd .git
    # RSA key pair
    ssh-keygen -f ./id_rsa -t rsa -b 4096 -N ""
    # or ecdsa-sha2-nistp384 key pair
    # ssh-keygen -f ./id_ecdsa -t ecdsa -b 384 -N ""
    ```

2. Update `.git/config` like this:

    ```
    [core]
        # ...
        # RSA key pair
        sshCommand = ssh -i .git/id_rsa
        # or ecdsa-sha2-nistp384 key pair
        # sshCommand = ssh -i .git/id_ecdsa
    ```

3. Add public key (`id_rsa.pub` or `id_ecdsa.pub`) to the repository's deploy keys.

# HISTORY

- December 2026:
  - Added doas & run0 support.
  - Replaced SSH deploy key example from ed25519 to ecdsa (nistp384).
- October 2025, Originally compiled by Keyu Tao (taoky@ustclug.org)
