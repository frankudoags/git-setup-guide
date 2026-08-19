# Git & GitLab setup on a new Mac

How to sign in to GitLab, configure SSH, and keep **personal (GitHub)** and **work (GitLab)** git identities separate on one machine.

> Replace all `<...>` placeholders below with your own values.

---

## 1. Install the GitLab CLI (`glab`)

```bash
brew install glab
```

## 2. Sign in to gitlab.com

```bash
glab auth login --hostname gitlab.com --web
```

- A browser opens; approve the login.
- The token is stored in the macOS keychain.
- Check status with:

```bash
glab auth status
```

## 3. Generate an SSH key (one per machine)

```bash
ssh-keygen -t ed25519 -C "<your-gitlab-username>" -f ~/.ssh/id_ed25519_work -N ""
```

## 4. Register the key with GitLab

```bash
glab ssh-key add ~/.ssh/id_ed25519_work.pub --title "<machine-name>"
```

Add it to the SSH agent (so you don't type a passphrase each time):

```bash
eval "$(ssh-agent -s)" >/dev/null 2>&1
ssh-add ~/.ssh/id_ed25519_work
```

## 5. Point git at the key in `~/.ssh/config`

Append to `~/.ssh/config`:

```
Host gitlab.com
  User git
  HostName gitlab.com
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
```

## 6. Trust the host and test

```bash
ssh-keyscan -t ed25519 gitlab.com 2>/dev/null >> ~/.ssh/known_hosts
ssh -T git@gitlab.com
```

You should see: `Welcome to GitLab, @<your-gitlab-username>!`

---

## 7. Keep separate identities for GitHub vs GitLab

The trick is **conditional git config**: git picks a different `user.name` / `user.email` depending on which folder the repo lives in.

### 7a. Global (personal / GitHub) identity

```bash
git config --global user.name "<github-username>"
git config --global user.email "<github-email>"
```

### 7b. Create a work-identity config file

```bash
mkdir -p ~/.config/git
cat > ~/.config/git/work-config <<'EOF'
[user]
    name = <work-git-name>
    email = <work-email>
EOF
```

### 7c. Apply it only inside your work folder

Add to `~/.gitconfig`:

```ini
[includeIf "gitdir:/path/to/your/work/folder/"]
	path = ~/.config/git/work-config
```

Now any repo under `/path/to/your/work/folder/` automatically uses the work
identity; everywhere else uses the personal one.

### Verify

Inside a work repo:

```bash
git config user.name
git config user.email
```

Outside a work repo it shows the personal identity.

---

## Clone & open a merge request

```bash
# clone over SSH
git clone git@gitlab.com:<your-group>/<your-repo>.git

# inside the repo, open an MR
glab mr create
```
