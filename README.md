# apt.campus-rissen.de

Signierte Paketquelle für IServ-Zusatzpakete der Stadtteilschule Rissen. Die Pakete erscheinen
nach dem Eintragen in der IServ-Paketverwaltung (Verwaltung > Pakete) und lassen sich dort installieren.

## Paketquelle auf einem IServ eintragen (einmalig, als root)

    curl -fsSL https://apt.campus-rissen.de/key.asc | gpg --dearmor -o /usr/share/keyrings/campus-rissen.gpg
    echo "deb [signed-by=/usr/share/keyrings/campus-rissen.gpg] https://apt.campus-rissen.de stable main" \
      > /etc/apt/sources.list.d/campus-rissen.list
    apt-get update

Schlüssel-Fingerprint: `BF0F 6B83 97DD 7E27 9891 9033 AE84 C1FC 092F 3FD2`

## Pakete

| Paket | Repository |
|---|---|
| iserv-elternstatus | [Stadtteilschule-Rissen/iserv-elternstatus](https://github.com/Stadtteilschule-Rissen/iserv-elternstatus) |
| iserv-tfk-manager | [Stadtteilschule-Rissen/iserv-tfk-manager](https://github.com/Stadtteilschule-Rissen/iserv-tfk-manager) |
| iserv-schuldock-weiterleitung | [Stadtteilschule-Rissen/iserv-schuldock-weiterleitung](https://github.com/Stadtteilschule-Rissen/iserv-schuldock-weiterleitung) |

## Wie es funktioniert

- Jedes Paket-Repository hängt bei einem Release die `.deb` an das GitHub-Release.
- `.github/workflows/publish.yml` sammelt stündlich (oder per „Run workflow“) alle `.deb` aus den
  Releases der Repositories in `packages.txt`, signiert den Index und veröffentlicht ihn über
  GitHub Pages. Ältere Versionen bleiben erhalten.
- `apt.campus-rissen.de` ist ein nginx-Proxy auf dem IServ (`/etc/nginx/sites-available/apt.conf`)
  auf `stadtteilschule-rissen.github.io/apt/`.

Neues Paket: Repository in `packages.txt` eintragen. Damit IServ es in der Paketverwaltung zeigt,
braucht das Paket in `debian/control` die Zeile
`XB-Tag: suite::iserv:portal, role::plugin`.
