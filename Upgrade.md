# Upgrade

Upgrade notes, newest first. Each section is one hop; skipping a version means doing every hop in
between.

## From v1 to v2

v1 staged your build into a local directory and rsynced it to a server running `rrsync`. v2 drops
rsync: your own `./mvnw deploy` talks to the server over ssh, through
[m2ssh](https://github.com/martinpaljak/m2ssh).

The action changed with it: v1 deployed for you, v2 only sets up the runner - the ssh key and the
host pin - and you run the deploy.

> [!NOTE]
> Nothing about v1 breaks. It lives on the `main` branch, `@v1` keeps resolving, and you can take
> your time.

You need three edits: the server, the pom, the workflow. **Do them in that order**: a pom pointing
at `m2ssh://` fails while the server still runs `rrsync`.

### 1. The server

Install the binary. It's static, so copying it is the whole install:

```console
$ curl -LO https://github.com/martinpaljak/m2ssh/releases/latest/download/m2ssh-linux-amd64
$ sudo install -m 755 m2ssh-linux-amd64 /usr/local/bin/m2ssh
```

Then swap the forced command in `~/.ssh/authorized_keys`:

```
# v1
restrict,command="/usr/bin/rrsync -no-del /srv/maven" ssh-ed25519 AAAA... ci

# v2
restrict,command="/usr/local/bin/m2ssh server /srv/maven --prefix pro.javacard --principal ci@example.com" ssh-ed25519 AAAA... ci
```

The options on that line decide what the key may publish:

| Option | What it does |
|--------|--------------|
| `--prefix pro.javacard` | Confines the key to a path prefix. Repeatable. Name a group, an artifact, or a single version directory |
| `--snapshots` | Allows only `-SNAPSHOT` versions. Add `--releases` to allow both |
| `--git /var/lib/m2ssh.git` | One publish, one commit. `git init --bare` is the whole setup |
| `--principal ci@example.com` | Who this key publishes as. Shows up in the log line and as the git author |

> [!IMPORTANT]
> Prefixes match whole path segments, and the path is `groupId/artifactId/version/file` with dots
> turned into slashes. `--prefix pro.javacard.gp` covers every version of `pro.javacard:gp`, not
> `pro.javacard:gptool`. Check yours before you wonder why the server refuses your publish.

Then ssh in. Your key tells you what it may do, and publishes nothing:

```console
$ ssh mvn@maven.example.com
m2ssh: this is a publishing endpoint, not a shell.

  server         m2ssh v26.08.24 linux/amd64, speaking m2ssh-1
  publishing as  ci@example.com
  repository     /srv/maven
  may write      pro/javacard/
  versions       releases and snapshots
  git mirror     off
```

Keep serving the tree over https the way you do today. m2ssh writes plain files and reads nothing
back.

### 2. The pom

v1 needed nothing here, because rsync doesn't care what it copies. v2 publishes through a Maven
transport, so say so:

```xml
<pluginRepositories>
  <pluginRepository>
    <id>javacard-pro</id>
    <url>https://mvn.javacard.pro/maven/</url>
  </pluginRepository>
</pluginRepositories>

<build>
  <extensions>
    <extension>
      <groupId>pro.javacard</groupId>
      <artifactId>m2ssh-maven</artifactId>
      <version>26.08.24</version>
    </extension>
  </extensions>
</build>

<distributionManagement>
  <repository>
    <id>javacard-pro</id>
    <url>m2ssh://mvn@maven.example.com</url>
  </repository>
  <snapshotRepository>
    <id>javacard-pro</id>
    <url>m2ssh://mvn@maven.example.com</url>
  </snapshotRepository>
</distributionManagement>
```

Three things to watch:

* The url carries no path. `m2ssh://[user@]host[:port]` is the whole thing, because the forced
  command decides where the repository lives and your pom can't override it.
* `<pluginRepositories>`, not `<repositories>`. Maven resolves a build extension the way it
  resolves a plugin. If you also depend on artifacts from there, declare both.
* Only `deploy` reads `<distributionManagement>`, so anyone who clones your project and builds it
  can ignore this page. The extension comes over https like any other artifact.

### 3. The workflow

```yaml
# v1
- uses: martinpaljak/maven-ssh-deploy@v1
  with:
    user: mvn@maven.example.com
    key: ${{ secrets.SSH_KEY }}
    host_fp: SHA256:auiF3n...
    path: releases
    snapshots: SNAPSHOTS
    args: -pl '!:my-cli'

# v2
- uses: martinpaljak/maven-ssh-deploy@v2
  with:
    user: mvn@maven.example.com
    key: ${{ secrets.SSH_KEY }}
    host_fp: SHA256:auiF3n...
- run: ./mvnw -B deploy -pl '!:my-cli'
```

`user`, `key`, `host_fp`, `host`, `pull` and `unsigned` mean exactly what they did in v1, and the
guards are the same: pull requests are refused unless you set `pull: true`, tags must carry your
signature unless you set `unsigned: true`.

> [!WARNING]
> One difference: a guard now fails the job instead of skipping it. A step that sets up nothing and
> exits happily would leave your own deploy step to die later with an ssh error that tells you
> nothing.

#### Inputs that are gone

Pass any of these and the step fails:

| Input | Where it went |
|-------|---------------|
| `path` | `--prefix` on the server. Your workflow doesn't get a say any more |
| `snapshots` | Same. `--releases` and `--snapshots` on the server decide |
| `args` | Onto your own `run: ./mvnw deploy ...` line, where you can use the whole of Maven |

Where your key may write now lives on the server: a workflow somebody has tampered with can't
write outside your prefix, because nothing it says reaches that decision.

### Publishing from your workstation

The same publish works from your laptop. Put the host in `~/.ssh/config`:

```
Host maven.example.com
    User mvn
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Then `./mvnw deploy` does from your laptop what it does on CI.

> [!TIP]
> Agent holding a lot of keys? ssh can run out of tries before it reaches the right one. Pin it:
> `-Dm2ssh.key=SHA256:...`

---

Why any of this exists: [Martin's Manifesto](Home).
