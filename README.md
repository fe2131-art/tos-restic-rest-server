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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-restic-rest-server#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
