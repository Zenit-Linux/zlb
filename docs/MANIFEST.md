# zlb.toml — manifest

Wszystkie sekcje są opcjonalne (wartości domyślne w `src/config.zsharp`, `defaults()`). Każdy klucz można nadpisać z CLI:
`--set sekcja.klucz=wartość` (bool/liczba rozpoznawane; dla kluczy-list wartości po przecinku).

## [distro]
| klucz | domyślnie | opis |
|---|---|---|
| name, id, version, codename | Zenit Linux / zenit / rolling | `id`: `[a-z0-9._-]`; `version` wymagane |
| arch | x86_64 | `x86_64` albo `aarch64` (aarch64: tylko UEFI → `boot.bios = false`) |
| base | tumbleweed | baza openSUSE: `tumbleweed` \| `slowroll` \| `leap` (`opensuse-tumbleweed` = alias tumbleweed). Wybiera domyślne repozytoria i pakiet wydania |
| base_version | | tylko `leap`: wersja `X.Y`, np. `16.0` (wymagana) |
| release_package | auto | pakiet wydania: `openSUSE-release` (Tumbleweed, Slowroll, Leap < 16) albo `Leap-release` (Leap 16+); wpisz własny, by nadpisać |
| hostname, locale, keymap, timezone | zenit, en_US.UTF-8, us, UTC | zapisywane do `/etc/hostname`, `locale.conf`, `vconsole.conf`, `localtime` |
| iso_label | z `id`+`version` | etykieta woluminu (≤ 32 znaki); używana w `root=live:CDLABEL=` |
| publisher, url | | metadane ISO |

## [build]
`work_dir` (build), `output_dir` (out), `cache_dir` (.zlb-cache), `iso_name` (`{id}-{version}-{arch}.iso`),
`formats` (`iso`, `squashfs`, `tar`, `rootfs`), `compression` (zstd/xz/gzip/lz4), `compression_level` (zstd), `block_size` (1M),
`profile` (live; widoczny w warunkach `[profile=…]` listy pakietów), `tags` (warunki `[tag=…]`),
`source_date_epoch` (puste = brak; ustawione → znaczniki czasu squashfs/ISO deterministyczne).

## [atomic], [installer], [desktop], [zsi] (od 0.2)
**`[atomic]`** — wariant atomowy (root tylko do odczytu, zmiany przez `transactional-update`): `enabled` (false), `packages`
(transactional-update, snapper, btrfsprogs — dokładane do listy), `secret_env` (`ZLB_ATOMIC_SECRET`), `sign` (true), `require_secret` (false).
Znacznik `/etc/zenit/atomic` w obrazie; root ro + overlay `/etc` + snapper ustawia instalator (`zenit-atomic-setup`, repo Installer).
Gdy `sign` i w zmiennej `secret_env` jest sekret, obok obrazu powstaje `<obraz>.atomic.sig` = HMAC-SHA256 z pliku `<obraz>.sha256`
(weryfikacja: `openssl dgst -sha256 -hmac "$SEKRET" <obraz>.sha256`). Sekret nie trafia do obrazu ani logu.

**`[installer]`** — instalator Zenit Linux (repo Installer: Calamares + moduły Z#). `mode`: `none` \| `fullscreen` (pełnoekranowy
instalator zamiast środowiska graficznego) \| `live-desktop` (tryb live ze środowiskiem `desktop.id` + skrót instalatora).
`source` (`git` \| `path`), `repo`, `ref`, `path`, `dist` (katalog z nakładką rootfs, `dist`), `compile` (`auto` \| `yes` \| `no`: kompilacja
skryptów `/usr/bin/zenit-*` (`#!/usr/bin/zsi`) zzc-em do natywnych binarek — sesja autologin nie zależy wtedy od zsi/LLVM w systemie live), `packages`, `fullscreen_packages`, `live_dm` (sddm).
`logo_url` (adres PNG logo marki; zwykły adres „blob” z GitHuba jest zamieniany na surowy; pusty = bez pobierania) i `logo` (lokalny plik PNG,
ma pierwszeństwo): zlb pobiera logo przy budowie i instaluje je w `etc/calamares/branding/zenit/zenit-logo.png` i `zenit-icon.png`,
`usr/share/zenit/logo-dark.png` oraz `usr/share/icons/hicolor/256x256/apps/zenit.png` (Calamares kończy się błędem, gdy `branding.desc`
wskazuje nieistniejący obraz). Gdy logo nie da się pobrać, budowa się nie przerywa — używany jest tymczasowy znak zastępczy
(tylko dla plików, których nie dostarczył `dist` instalatora).

**`[desktop]`** — `id`: środowisko trybu live (id z `desktops.json` instalatora, np. `plasma`). Dozwolone **tylko** z `installer.mode = live-desktop`
(wtedy wymagane); przy `fullscreen`/`none` musi być puste — środowisko wybiera użytkownik w instalatorze. Pakiety środowiska
(wzorce `pattern:…`, pakiety wspólne x11/wayland) zlb bierze z katalogu instalatora; środowisko niedostępne w bazie (`bases`) = błąd.

**`[zsi]`** — toolchain Z# w systemie (zsi, zsc, zzc, zst): `enabled` (true), `org` (Zenit-Linux), `tools` (`["zsi","zsc","zzc","zst"]` — zsi do natywnej kompilacji używa zsc; zzc i zst to kompilator Z# → C i transpilator, dostępne w systemie obok zsi/zsc),
`versions.<narzędzie>` (wymuszenie; domyślnie `[package] version` z `Z#.toml` repo narzędzia), `binary_dir` (gotowe binarki, np. z CI),
`core` (`git` \| `path` \| `none`: stdlib+runtime Z-Sharp do `/usr/share/z-sharp`, `ZS_HOME` przez `/etc/profile.d`), `core_repo`, `core_ref`, `core_path`, `packages`.
Binarki: `https://github.com/<org>/<narzędzie>/releases/download/<wersja>/<narzędzie>` (próbowany też tag z `v`).

Etapy: `ztools` (po `init`) i `installer` (po `overlay`). Warunki list pakietów: `base`, `mode`, `atomic`, `desktop` (docs/PACKAGES.md).

## [repos]
`defaults` (true: Tumbleweed OSS + non-OSS), `mirror` (https://download.opensuse.org), `gpg_auto_import`, `gpgcheck`.
Odporność na niespójne lustra: `refresh_retries` (4 próby `zypper refresh --force`, z `zypper clean --all` między nimi), `refresh_delay` (10 s pauzy), `fallback_mirrors` (lista głównych adresów luster, na które przełączane są repozytoria domyślne, gdy `mirror` nie daje spójnych metadanych; układ ścieżek jak w download.opensuse.org).
Własne repozytoria:
```toml
[repos.repo.packman]
name = "Packman"
url = "https://ftp.gwdg.de/pub/linux/misc/packman/suse/openSUSE_Tumbleweed/"
priority = 90
gpgcheck = true
```
Pakiet z konkretnego repo: `ffmpeg@packman` w `zlb.list`. Klucze GPG: pliki w `keys/`.

## [packages]
`manager` (`auto` | `zypper` | `zpm`; auto = zpm dla obrazów bez systemd, gdy zpm jest dostępny — zob. docs/INIT.md),
`list` (packages/zlb.list), `recommends` (false), `vendor_change` (true), `download_in_advance` (true), `exclude_docs` (true),
`lock` (wzorce do `zypper addlock` przed instalacją), `remove_nodeps` (po instalacji `rpm -e --nodeps`, dodatkowo do `!pkg` z listy).

## [init], [init.custom], [zpm]
`init.system` = `zenitd` | `systemd` | `custom` | `none` — wybór init obrazu (docs/INIT.md). Wspólne: `name` (nazwa init widoczna w warunkach `[init=…]`
listy pakietów; domyślnie = `system`), `profile` (profil zpm; domyślnie wg `system`).
Dla `zenitd`: `source` (git|path), `repo`, `ref`, `path`, `build` (true: `build_cmd` na hoście), `binary` (gotowa binarka, gdy `build = false`),
`installer` (scripts/install.sh), `prefix` (/usr), `compat` (aplety systemctl/journalctl/…), `default_target`, `enable` (jednostki włączane offline
przez `zenitctl enable`; błąd przerywa budowę), `enable_optional` (jak `enable`, ale błąd to tylko ostrzeżenie), `remove_systemd`, `systemd_packages` (używane tylko bez zpm).
Dla `custom` (dowolny init, np. OpenRC/runit/s6):
```toml
[init]
system = "custom"
name = "openrc"                 # opcjonalnie, do warunków [init=openrc] w zlb.list
profile = "nosystemd"           # profil zpm
[init.custom]
init_path = "/sbin/openrc-init" # parametr jądra init= (wymagane, ścieżka bezwzględna)
packages = ["openrc"]           # dodawane do listy pakietów
block_systemd = true            # obraz bez systemd (zpm: atrapa + blokady)
post = ["rc-update add devfs sysinit"]   # polecenia w chroot po instalacji
```
`[zpm]`: `binary` (ścieżka do zpm; domyślnie z PATH), `install_in_image` (true: zpm + `/etc/zpm/zpm.conf` trafiają do obrazu).

## [users], [live]
`users.root_password_hash` (hash crypt, np. `openssl passwd -6`), `users.lock_root`, `users.root_shell` (np. `/usr/bin/fish`; puste = bez zmian; gdy powłoki nie ma w obrazie — ostrzeżenie i /bin/bash), `[[users.account]]` (`name`, `uid`, `shell`, `groups`, `sudo`, `password_hash`, `ssh_keys`).
`live`: `enabled`, `user`, `password_hash` (puste = bez hasła), `groups`, `shell` (powłoka konta live, domyślnie `/bin/bash`; np. `/usr/bin/fish`), `autologin` (drop-in getty zenitd), `overlay` (`tmpfs` → overlayfs w RAM; inna wartość → surowe `rd.live.overlay=`), `kernel_params`.

## [initrd], [boot]
`initrd`: `add` (dmsquash-live), `omit` (systemd, systemd-initrd, systemd-networkd, plymouth), `drivers`, `extra_args` (do dracuta).
`boot`: `bios`, `uefi`, `secure_boot` (eksperymentalne: shim + podpisany grub z rootfs), `timeout`, `menu_title`, `kernel_params`.
Parametry jądra budowane są z: `root=live:CDLABEL=…`, `live.kernel_params`, `init=/sbin/init` (dla zenitd), `boot.kernel_params`.

## [cleanup], [checksums], [dirs]
`cleanup`: `paths`, `truncate_logs`, `reset_machine_id`, `remove_ssh_host_keys`. `checksums`: `sha256`, `sign_key` (GPG, podpis `.asc`).
`dirs`: nazwy katalogów projektu (domyślne jak w README).
