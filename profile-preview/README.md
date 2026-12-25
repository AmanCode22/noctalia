# Native power profiles on Fedora 44

[Draft PR #5953](https://github.com/noctalia-dev/noctalia/pull/5953) · [Fedora 44 x86-64 test build](https://github.com/AmanCode22/noctalia/actions/runs/51806099137/artifacts/17857084154) · [Test results](https://github.com/AmanCode22/noctalia/actions/runs/51806099137)

This is a contributor test build with the same feature code as the PR at `d022c0ff`. It is unsigned and intended for testing. GitHub requires sign-in to download the Actions archive. It contains Noctalia, its PAM helper and its assets. Use a Fedora 44 session with the normal Noctalia runtime dependencies installed.

## Try it without replacing the installed package

From the folder containing the downloaded ZIP, extract it to a new directory.

```bash
test_dir="$(mktemp -d "$HOME/noctalia-test.XXXXXX")"
unzip noctalia-fedora44.zip -d "$test_dir"
tar -xzf "$test_dir/noctalia-fedora44.tar.gz" -C "$test_dir"
cd "$test_dir/usr/local"
cp libexec/noctalia/noctalia-pam-helper bin/
chmod +x bin/noctalia bin/noctalia-pam-helper
```

Stop the current Noctalia instance using the same launcher or service that started it. Start the test copy from this directory in your Wayland session. The isolated settings keep test changes separate from your regular setup. Avoid testing screen locking in a session you rely on.

```bash
NOCTALIA_CONFIG_HOME="$test_dir/config" \
NOCTALIA_STATE_HOME="$test_dir/state" \
NOCTALIA_DATA_HOME="$test_dir/data" \
./bin/noctalia
```

Open **Settings → System → Power**. Select **TuneD** to discover the actual TuneD profiles even when tuned-ppd also runs. Use **Edit** on an entry to activate it, change the name or icon, or exclude it from cycling. Select **Deselect all** and enable just the desired profiles. Changes to preferences do not edit TuneD's definitions. Selecting a profile changes the system's real active profile.

The [example config](example.toml) shows the demo labels. It includes an isolated demo bar. Only copy the sections you want. For the same five-profile selection on a machine with more installed profiles, hide the additional entries in Settings.

## Roll back

Restore your previous active profile in Settings before quitting the test shell. Press Ctrl+C in its terminal and start your normal Noctalia launcher again. No package or service file is overwritten. The temporary directory contains the entire test installation and its isolated settings.

## Native UI

Captured in a headless Fedora 44 Sway session with a simulated TuneD system bus service. The fixture supplied profile names and switch results. It did not change CPU settings. Physical devices, real Polkit prompts and Niri still need testing.

### Settings

![Settings](settings.png)

### Control Center Home

![Control Center Home](home.png)

### Power tab with five visible profiles

![Power tab with five visible profiles](selector.png)

### Custom bar label and OSD

![Custom bar label and OSD](bar-osd.png)

### Live rename to Studio Mode

![Live rename to Studio Mode](renamed.png)

### Per-profile controls

![Per-profile controls](editor.png)
