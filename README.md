# Bitwarden (Snap) + Chrome (SSO/Extension): Complete resolution

**Context**
- Browser: Google Chrome ("Work" profile deleted then recreated).
- Bitwarden Desktop: **Snap** package (`bitwarden 2025.10.0 rev 148`, temporary revert to **rev 147**).
- Problems encountered: Bitwarden crash (Electron/GTK), blank page on `https://xxxx.xxxxxx.fr/Home/` (SSO loop), Bitwarden Chrome extension blocked (infinite spinner).

---

## 🔎 Symptoms
1. **Bitwarden Desktop (snap)** no longer opened, `gdk-pixbuf` / `MESA-LOADER` errors / GTK crash.
2. **xxxx (Chrome/Firefox)**: blank page, `302` SSO redirection working on the `curl` side but blocked in the browser.
3. **Bitwarden Chrome extension**: pop-up loading in a loop.
4. **Browser integration** refused by the app: message "**Browser integration not supported on Linux**" (expected behavior).

---

## ✅ TL;DR: Effective fixes
1. **Bitwarden Desktop (snap)**: purge of the caches, launch with `--disable-gpu`, and **revert** to the previous revision if necessary.
2. **xxxx blank page**: **clear cookies + storage** for `xxxx.xxxxxx.fr` and `sso.xxxxxx.fr` (the cause: corrupted SSO/cookies state).
3. **Bitwarden extension**: **cleanly reinstall** the extension + clean its local data; **no** Desktop integration (Linux not supported).
4. **Chrome "Work" profile**: **delete the corrupted profile** then **create a new profile** → everything works again.

---

## 🧰 Detailed procedure (step by step)

### A) Bitwarden Desktop (snap): repair
**1) Check the Snap runtimes and interfaces**
```bash
sudo snap refresh snapd core22
snap list | egrep 'gtk-common-themes|gnome-42-2204' || true
sudo snap install gtk-common-themes || true

# Typical Bitwarden interfaces
snap connections bitwarden
sudo snap connect bitwarden:password-manager-service
```

**2) Purge the local caches of the Snap**
```bash
rm -rf ~/snap/bitwarden/common/.cache/gio-modules \
       ~/snap/bitwarden/common/.cache/gdk-pixbuf-2.0 2>/dev/null || true
```

**3) Relaunch while bypassing the GPU acceleration**
```bash
snap run bitwarden --disable-gpu
```

**4) If still unstable: go back to the previous revision**
```bash
snap info bitwarden | sed -n '1,140p'   # vérifier les rev
sudo snap revert bitwarden               # ex : 148 → 147
snap run bitwarden --disable-gpu
```

**5) (Optional) Create a "no GPU" launcher in the menu**
```bash
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/bitwarden-no-gpu.desktop <<'EOF'
[Desktop Entry]
Name=Bitwarden (no GPU)
Comment=Open Bitwarden with GPU acceleration disabled
Exec=sh -c 'snap run bitwarden --disable-gpu'
Terminal=false
Type=Application
Icon=/snap/bitwarden/current/meta/gui/icon.png
Categories=Utility;Security;
StartupWMClass=Bitwarden
EOF

update-desktop-database ~/.local/share/applications 2>/dev/null || true
```

**Notes**
- The AppArmor/Secret Service warning disappears after:
  `sudo snap connect bitwarden:password-manager-service`
- The message "**Browser integration not supported on Linux**" is **normal** → no Desktop/extension integration on Linux.

---

### B) xxxx (`https://xxxx.xxxxxx.fr/Home/`): blank page
**1) Check the network chain (done)**
```bash
getent ahosts xxxx.xxxxxx.fr
curl -I https://xxxx.xxxxxx.fr/Home/ --max-time 10            # 302 → SSO
curl -I "https://sso.xxxxxx.fr/cas/login?service=..." --max-time 10  # 200
```

**2) Fix on the browser side (cause: broken cookies/SSO)**
- Open a **private tab**: if it works → corrupted cookies in the profile.
- **Clear only** the site data:
  - `xxxx.xxxxxx.fr` and `sso.xxxxxx.fr` (Chrome: padlock → Cookies and site data → **Clear**).
- Allow **cookies** and **redirections** for `*.xxxxxx.fr` and `sso.xxxxxx.fr`:
  - `chrome://settings/cookies` → "Sites that can always use cookies" → add `[*].xxxxxx.fr` and `sso.xxxxxx.fr`.
- If the loop persists: check that no blockers (uBlock/AdGuard/NoScript) filter `*.xxxxxx.fr`.

Result: **page OK** after targeted cleaning of the site data.

---

### C) Bitwarden extension (Chrome): infinite spinner
**1) Restart the extension cleanly**
- `chrome://extensions/?id=nngceckbapebfimnlniiiahkandclblb`
- Developer mode ON → **Disable** then **Enable** → **Update**

**2) Clean the Bitwarden data (sites)**
- `chrome://settings/siteData` → search **bitwarden** → **Delete**:
  - `vault.bitwarden.com`, `identity.bitwarden.com`, `api.bitwarden.com`

**3) Reinstall the extension (if needed)**
- Delete the extension then `chrome://restart`
- Reinstall from the **Chrome Web Store** (official)
- **Log in** and **unlock** with the **master password**
  (biometrics/desktop integration: **not supported** under Linux)

**4) (Optional) Logs if it still loops**
- `chrome://extensions/?id=...` → **Inspect** the **Service worker** → note the first error (CORS/cookies).

---

### D) Chrome: corrupted "Work" profile → recreate
**GUI method**
1. `chrome://quit` to close all the windows
2. Profile choice screen → **⋮** on "Work" → **Delete**
3. **Create** a new profile, set it as **default**

**CLI method (if needed)**
```bash
# List the profiles
sudo apt update -y && sudo apt install -y jq
jq -r '.profile.info_cache | to_entries[] | "\(.key)\t\(.value.name)"' \
  ~/.config/google-chrome/'Local State'

# Replace Profile X with the directory of the "Work" profile to delete
PF="Profile 2"
rm -rf ~/.config/google-chrome/"$PF" ~/.cache/google-chrome/"$PF"
grep -El "Profile 2|--profile-directory=.*Profile 2" ~/.local/share/applications/*.desktop 2>/dev/null | xargs -r rm -f
```

---

## 🧪 Final checks
- Bitwarden Desktop opens (through the **no GPU** launcher if needed).
- Chrome: `https://xxxx.xxxxxx.fr/Home/` shows the page after SSO (no blank).
- Bitwarden extension: pop-up accessible, login OK, unlocking with the master password.
- Snap: `bitwarden:password-manager-service` **connected**.

---

## 📝 Reminders & good practices
- For Bitwarden Desktop (Electron): in case of artifacts/crash, **`--disable-gpu`** is the safe workaround.
- For the SSO: if a page becomes blank again, test in **private browsing**; if OK → **clear cookies** for the concerned domains only.
- Avoid the Desktop ↔️ Extension integration on Linux: not supported by Bitwarden (expected behavior).
- Keep the system time synchronized (NTP) to avoid SSO/TLS errors.

---

## 📎 Appendix: Useful commands (reference)
```bash
# Network/SSO
getent ahosts xxxx.xxxxxx.fr
curl -I -L https://xxxx.xxxxxx.fr/Home/ --max-time 15
curl -I "https://sso.xxxxxx.fr/cas/login?service=https%3A%2F%2Fxxxx.xxxxxx.fr%2FHome%2F" --max-time 10

# Bitwarden Snap
snap info bitwarden | sed -n '1,140p'
sudo snap revert bitwarden
snap run bitwarden --disable-gpu
sudo snap connect bitwarden:password-manager-service
```

_Last update: 2025-11-05_

