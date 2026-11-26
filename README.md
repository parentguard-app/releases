# ParentGuard — wydania

Publiczne instalatory agenta ParentGuard (kontrola rodzicielska). Kod źródłowy jest
prywatny; to repozytorium zawiera wyłącznie wydania.

Panel dla rodziców: **https://parentguard.app**

## Pobieranie

Najnowsza wersja: **[Releases → Latest](../../releases/latest)**

| System | Plik | Instalacja |
|---|---|---|
| Windows 10/11 | `ParentControl-Setup-<wersja>.exe` | uruchom jako administrator, podaj kod rodziny z panelu |
| macOS | `ParentControl-<wersja>.pkg` | otwórz i zainstaluj, potem w Terminalu: `sudo /Library/ParentControl/bin/parent-control --register` |
| Linux (Debian/Ubuntu) | `parent-control_<wersja>_amd64.deb` | `sudo apt install ./parent-control_<wersja>_amd64.deb`, potem `sudo parent-control --register` |
| Linux (Fedora/RHEL) | `parent-control-<wersja>.x86_64.rpm` | `sudo dnf install ./parent-control-<wersja>.x86_64.rpm`, potem `sudo parent-control --register` |
| Android 8+ | `parent-control-android.apk` | instrukcja w panelu (Ustawienia → Dodaj urządzenie) |

Kod rodziny znajdziesz w panelu: **Ustawienia → Rejestracja komputera**. Kod jest ważny 7 dni.

Po instalacji agent aktualizuje się sam z `https://parentguard.app/updates`; nie trzeba
wracać do tej strony.

## Weryfikacja

- Binarki macOS są podpisane i notaryzowane przez Apple, instalator Windows — podpisany
  Authenticode, APK — podpisany kluczem wydawcy.
- Każde wydanie zawiera `checksums.sha256`:
  ```bash
  shasum -a 256 -c checksums.sha256 --ignore-missing
  ```
- `manifest.json` jest podpisany kluczem Ed25519 (`manifest.json.sig`); agent weryfikuje
  ten podpis przed każdą aktualizacją.

## Prywatność i bezpieczeństwo

- Co agent zbiera i co widzą rodzice: https://parentguard.app/prywatnosc
- Informacja dla dziecka: https://parentguard.app/dla-dziecka
- Zgłoszenia bezpieczeństwa: privacy@parentguard.app (prosimy nie zgłaszać ich publicznie)
