# Data and recovery

Open **Preferences → Data** for a consistent SQLite backup download. Keep a private offline copy outside the Raspberry Pi. A backup contains personal notebook data and is not encrypted.

Restoration validates an isolated upload and shows a preview before replacing the entire notebook. It first preserves a validated pre-restore recovery snapshot, then replaces data transactionally and expires old forms. Exact schema versions 5 through 7 are supported, up to 64 MiB. Configuration/password files must be preserved separately.

Delete stations or QSOs from their edit page after confirmation. **Preferences → Trash** restores them independently. There is no permanent purge. Deleting a station does not erase its historical contacts; its callsign stays reserved until restored. A participant link to a trashed QSO becomes available again after restoration.

ADIF is contact interchange, not a full backup. ASCII ADI import supports up to 16 MiB/10,000 records with a preview, duplicate counts and unsupported-field disclosure. Unicode/custom QSObook data uses `APP_QSOBOOK_DATA`; other programs may ignore it. Imports preserve current registrations and never geocode automatically.

Read the [full data guide](https://github.com/erickfaria/QSObook/blob/main/docs/DATA.md) before restoration or interchange.
