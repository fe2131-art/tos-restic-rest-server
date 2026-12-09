# restic REST Server for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[restic REST Server](https://github.com/restic/rest-server)
— a backup repository server for the restic backup
client — for TerraMaster NAS devices running TOS 7.0+.

Single container, no external database, no web UI.
Packaged from the official restic container image,
`restic/rest-server:0.15.0` (amd64 + arm64).

## License

restic REST Server is licensed under the
**BSD-2-Clause**; see `upstream-LICENSE.txt`.

## First run

No password is packaged: on first start a random
password for the user `restic` is generated and saved
as `.password` in the app data folder. Connect the
restic client with
`rest:http://restic:<password>@<NAS>:18162/`.
Keep `.password` private and backed up with the data
folder. The connection is unencrypted HTTP and the
password is sent unencrypted, so use it only on a
trusted LAN and never expose it to the internet.
The first download is about 8 MB.

## Package contents

The submitted package
(`restic-rest-server-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`,
`restic-rest-server-fe2131art.lang` and
`restic-rest-server-fe2131art.svg`. Package sources
are under `src/restic-rest-server/`.
