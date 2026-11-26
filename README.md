# ParentGuard — releases

Public installers for the ParentGuard agent (parental controls for children's computers
and Android phones). The source code is private; this repository only hosts releases.

Parent dashboard: **https://parentguard.app**

## Download

Latest version: **[Releases → Latest](../../releases/latest)**

| System | File | Install |
|---|---|---|
| Windows 10/11 | `ParentControl-Setup-<version>.exe` | run as administrator and enter the family code from the dashboard |
| macOS | `ParentControl-<version>.pkg` | open and install, then in Terminal: `sudo /Library/ParentControl/bin/parent-control --register` |
| Linux (Debian/Ubuntu) | `parent-control_<version>_amd64.deb` | `sudo apt install ./parent-control_<version>_amd64.deb`, then `sudo parent-control --register` |
| Linux (Fedora/RHEL) | `parent-control-<version>.x86_64.rpm` | `sudo dnf install ./parent-control-<version>.x86_64.rpm`, then `sudo parent-control --register` |
| Android 8+ | `parent-control-android.apk` | see the dashboard (Settings → Add device) |

The family code is in the dashboard under **Settings → Computer registration**; it is valid
for 7 days. After installation the agent updates itself from `https://parentguard.app/updates`,
so you do not need to come back here.

## Verify

- macOS binaries are signed and notarized by Apple, the Windows installer is Authenticode-signed,
  the APK is signed with the publisher key.
- Every release includes `checksums.sha256`:
  ```bash
  shasum -a 256 -c checksums.sha256 --ignore-missing
  ```
- `manifest.json` is signed with an Ed25519 key (`manifest.json.sig`); the agent verifies this
  signature before every update.

## Privacy and security

- What the agent collects and what parents see: https://parentguard.app/prywatnosc
- Information for children: https://parentguard.app/dla-dziecka
- Security reports: privacy@parentguard.app (please do not report them publicly)

---

### Po polsku

Instalatory agenta ParentGuard. Pobierz plik dla swojego systemu z
[najnowszego wydania](../../releases/latest), zainstaluj i podaj kod rodziny z panelu
(Ustawienia → Rejestracja komputera). Agent aktualizuje się sam. Panel: https://parentguard.app
