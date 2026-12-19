# git-keeper

Works like etckeeper, but tracks git repos specified instead of just `/etc`.

No third-party dependencies required. Python >= 3.10 (as the one for Ubuntu 22.04). It's expected for this script to run in supported Ubuntu LTS and Debian (5 years, ESM and ELTS excluded).

As `gitkeeper` conflicts with `mrb`, it's renamed to `git-keeper` now.

Available in [GitHub](https://github.com/taoky/git-keeper) and [Debian GitLab (Salsa)](https://salsa.debian.org/taoky/git-keeper).

## Install

### Debian install

You could download the `.deb` file from [Releases](https://github.com/taoky/git-keeper/releases/tag/rolling) page. And then install it with `apt` -- it has very minimal dependencies so it should install smoothly.

Note that it's recommended to remove `/usr/local/bin/gitkeeper` or `/usr/local/bin/git-keeper` if you have installed it manually before.

### Single file install

```shell
sudo wget https://github.com/taoky/git-keeper/raw/master/git-keeper -O /usr/local/bin/git-keeper
sudo chmod +x /usr/local/bin/git-keeper
sudo ln -s /usr/local/bin/git-keeper /usr/local/bin/git-kp
```

Create `~/.git-keeper.conf` for personal repositories or `/etc/git-keeper.conf` for system-wide repositories. See the [configuration examples](#config-example).

If you're using bash, you could download the completion script:

```shell
sudo wget https://github.com/taoky/git-keeper/raw/master/completions/git-keeper.completion.bash -O /etc/bash_completion.d/git-keeper
```

If you want to add motd, add following files:

```shell
sudo wget https://github.com/taoky/git-keeper/raw/master/motd/99-git-keeper -O /etc/update-motd.d/99-git-keeper
sudo chmod +x /etc/update-motd.d/99-git-keeper
sudo wget https://github.com/taoky/git-keeper/raw/master/motd/git-keeper-motd.service -O /etc/systemd/system/git-keeper-motd.service
sudo wget https://github.com/taoky/git-keeper/raw/master/motd/git-keeper-motd.timer -O /etc/systemd/system/git-keeper-motd.timer
sudo mkdir -p /etc/git-keeper.d
sudo wget https://github.com/taoky/git-keeper/raw/master/motd/motd-clean.tmpl -O /etc/git-keeper.d/motd-clean.tmpl
sudo wget https://github.com/taoky/git-keeper/raw/master/motd/motd-dirty.tmpl -O /etc/git-keeper.d/motd-dirty.tmpl
sudo systemctl enable --now git-keeper-motd.timer
```

## Help

```console
$ git-keeper help
usage: git-keeper [-h] [--config CONFIG] [--parallel PARALLEL] [--version]
                  {status,commit,update,vcs,ls,diff,motd,help} ...

Tracks specified git repos for sysadmins.

positional arguments:
  {status,commit,update,vcs,ls,diff,motd,help}
    status              Show status of repo(s)
    commit              Add all and commit changes in repo(s) on behalf of
                        current user
    update              Push/pull repo(s) with remote
    vcs                 Run a git command on repo(s)
    ls                  Just list all repos
    diff                Show changes in given repo
    motd                Generate MOTD output
    help                Show help

options:
  -h, --help            show this help message and exit
  --config, -c CONFIG   Use only this file for repositories and settings
  --parallel, -p PARALLEL
                        Threads to use for status and update commands
  --version, -v         show program's version number and exit
```

`PARALLEL` defaults to 8.

A special name, `.`, could be used to represent the current directory repo if it exists in config file. This means that you could set `alias gitkp="git-keeper vcs ."` and enjoy `gitkp` same as how you use `git` before. Also, you could put a symlink named `gitkp` to `/usr/local/bin` pointing to `git-keeper`, and then use `gitkp` directly.

## Example

![Screenshot](assets/example.png)

## Finding all git repos

```bash
sudo find / -name .git -type d -xdev 2>/dev/null
```

## Config example

You can use either file alone. By default, git-keeper reads the system file first and then adds your personal repositories. If both files are missing, the command fails. A file with no repositories gives an empty list.

### `/etc/git-keeper.conf`

```ini
[.config]
# Use sudo (default), doas or run0 to switch users.
# The MOTD service runs as root and uses runuser to switch users.
privilege-command = sudo
motd-template-dirty = /etc/git-keeper.d/motd-dirty.tmpl
motd-template-clean = /etc/git-keeper.d/motd-clean.tmpl

[rsyncd]
path = /etc/rsyncd

[systemd-network]
path = /etc/systemd/network

[repos]
path = /home/mirror/repos
user = mirror
```

By default git-keeper would try to get the owner of specified folder and use it as the user to run git. You can specify a user in the config file to override this.

### `~/.git-keeper.conf`

```ini
[user]
email = me@example.com
name = example

[dotfiles]
path = ~/dotfiles

[repos]
path = ~/repos

[.config]
privilege-command = doas
```

With both examples, `git-keeper ls` lists `rsyncd`, `systemd-network`, `repos` and
`dotfiles` (plus `.` inside a configured repository). The personal `[repos]` section replaces the entire system section, so Git runs as the owner of `~/repos` without inheriting `user = mirror`. Options in `[.config]` override individual system settings. Different names in different files cannot refer to the same resolved repository path.

Only the personal file reserves `[user]` for your identity and expands `~/` in repository paths. Other relative paths are relative to the working directory.

- Use `git-keeper -c /etc/git-keeper.conf status` for system repositories alone, or `git-keeper -c ~/.git-keeper.conf status` for personal repositories alone.
- When launched through `sudo`, `doas` or `run0`, git-keeper loads only system repositories and settings by default. A direct root login also reads root's personal file.
- `git-keeper motd` defaults to the system file. An explicit `-c FILE` selects only that file for repositories and settings for every command, including MOTD.

The `commit` and `vcs` commands read your identity from `[user]` in `~/.git-keeper.conf`. If the email is missing, git-keeper checks your global Git configuration. If neither provides an email, git-keeper prompts for one and saves it in `~/.git-keeper.conf`. The name defaults to your username. Other commands do not prompt for an email.

When you launch git-keeper through `sudo`, `doas` or `run0`, it uses the original caller's commit identity even with `-c`.

## Practice of SSH deploy key

git-keeper would not try to push repositories when it has a HTTP(S) remote (as you need to type in password/code in most cases). So you might what to use SSH deploy key.

However, GitHub does not support to use a same deploy key for multiple repositories. In this case you can create a deploy key for each repository:

1. Create a SSH key pair inside the `.git` directory of the repository.

    ```bash
    cd .git
    # RSA key pair
    ssh-keygen -f ./id_rsa -t rsa -b 4096 -N ""
    # or ecdsa-sha2-nistp384 key pair
    # ssh-keygen -f ./id_ecdsa -t ecdsa -b 384 -N ""
    ```

2. Update `.git/config` like this:

    ```ini
    [core]
        # ...
        # RSA key pair
        sshCommand = ssh -i .git/id_rsa
        # or ecdsa-sha2-nistp384 key pair
        # sshCommand = ssh -i .git/id_ecdsa
    ```

3. Add public key (`id_rsa.pub` or `id_ecdsa.pub`) to the repository's deploy keys.
