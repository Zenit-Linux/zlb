# packages/zlb.list

```
# komentarz            (także na końcu linii, po spacji)
bash coreutils         # kilka pakietów w linii
@pattern:base          # wzorzec zypper (zypper install -t pattern base)
?sof-firmware ?hwinfo      # pakiety OPCJONALNE: instalowane pojedynczo po głównej transakcji; brak pakietu/konflikt = ostrzeżenie, nie błąd budowy
-systemd               # blokada (zypper addlock) — solver nie zainstaluje
!systemd               # po instalacji: rpm -e --nodeps (gdy trafił jako zależność) + blokada
ffmpeg@packman         # z konkretnego repozytorium (alias z [repos])
[arch=x86_64] ucode-intel
[arch!=aarch64,tag=gui] xorg      # warunki po przecinku = AND, != to negacja
[profile=live] calamares
[init=zenitd] zenit-tools
%include desktop.list  # względem bieżącego pliku, maks. głębokość 8
```
Klucze warunków: `arch`, `profile`, `init`, `tag`. Błędy wskazują `plik:linia`. Pakiet jednocześnie instalowany i blokowany jest błędem.
Wynik sprawdzisz: `zlb list-packages [--profile P --tag T --arch A]`.


## Warunki dodane w 0.2
`[base=tumbleweed|slowroll|leap]`, `[mode=none|fullscreen|live-desktop]` (installer.mode), `[atomic=yes|no]`, `[desktop=<id>]` (desktop.id; puste poza live-desktop). Łączenie jak dotąd: `[base=leap,atomic=yes] pakiet`, negacja `!=`.

## Wymagane przez initramfs live

Dracut z modułem `dmsquash-live` potrzebuje w rootfs pakietów `dracut`, `device-mapper` (moduł `dm`: dmsetup + reguły udev), `tar`, `gzip`, `cpio`, `xz` (img-lib). Instalacja z `--no-recommends` ich nie dociąga; brak daje błąd `Module 'dmsquash-live' depends on module 'dm', which can't be installed`.
