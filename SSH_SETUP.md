# SSH Setup for GitHub, Bitbucket & GitLab

## 1. Generate SSH Keys

### GitHub
```bash
ssh-keygen -t ed25519 -C "your_email@gmail.com" -f ~/.ssh/id_ed25519_github
```

### Bitbucket
```bash
ssh-keygen -t ed25519 -C "your_email@gmail.com" -f ~/.ssh/id_ed25519_bitbucket
```

### GitLab
```bash
ssh-keygen -t ed25519 -C "your_email@gmail.com" -f ~/.ssh/id_ed25519_gitlab
```

## 2. Configure SSH

Create/Edit:

```bash
vi ~/.ssh/config
```

```text
# GitHub
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github
    IdentitiesOnly yes

# Bitbucket
Host bitbucket.org
    HostName bitbucket.org
    User git
    IdentityFile ~/.ssh/id_ed25519_bitbucket
    IdentitiesOnly yes

# GitLab
Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/id_ed25519_gitlab
    IdentitiesOnly yes
```

## 3. Upload Public Keys

```bash
cat ~/.ssh/id_ed25519_github.pub
```

Add to GitHub → Settings → SSH and GPG Keys.

## SSH Agent Setup

Start agent:

```bash
eval "$(ssh-agent -s)"
```

Add key:

```bash
ssh-add ~/.ssh/id_ed25519_github
```

Verify:

```bash
ssh-add -l
```

## Testing

### GitHub

```bash
ssh -T git@github.com
```

### Bitbucket

```bash
ssh -T git@bitbucket.org
```

### GitLab

```bash
ssh -T git@gitlab.com
```

## Troubleshooting

### Could not open a connection to your authentication agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_github
```

### Permission denied (publickey)

Verify:

```bash
cat ~/.ssh/config
cat ~/.ssh/id_ed25519_github.pub
ssh -vT git@github.com
```

### identity_sign: private key contents do not match public

Generate the public key again from the private key:

```bash
ssh-keygen -y -f ~/.ssh/id_ed25519_github > ~/.ssh/id_ed25519_github.pub
```

Then re-upload the key to GitHub.

### Useful Diagnostics

```bash
ssh -G github.com
ssh -vT git@github.com
ssh -vvvT git@github.com
ssh-keygen -lf ~/.ssh/id_ed25519_github.pub
ssh-add -l
```

## Clone Examples

```bash
git clone git@github.com:deepeshbarod80/RESTful-Product-Management-API.git
```
