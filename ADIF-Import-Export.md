KLog reads and writes the **ADIF** (Amateur Data Interchange Format) standard used by virtually every logging program, which makes it easy to move QSOs in and out of KLog.

## Importing

From the [Main Menu](MainMenu), **File → Import from ADIF ...** imports an ADIF file into the currently selected log. This is the standard way to:

* Bring in QSOs from another logging program when switching to KLog.
* Merge in QSOs logged elsewhere (e.g. a portable/contest logger) into your main KLog logbook.
* Recover QSOs from a backup ADIF export.

<img width="196" height="157" alt="imagen" src="https://github.com/user-attachments/assets/1cfe4e07-45b8-4bac-9b3a-8d3bd62c9807" />

KLog checks for duplicate QSOs during import (see the **Dupe time range** option in [Settings → Miscellaneous](Settings#miscellaneous)).

## Exporting

* **File → Export to ADIF ...** exports the current log only.
* **File → Export all logs to ADIF ...** exports every log in the database into one ADIF file.
* From [Search](Search), **Export Highlighted** exports just the selected/searched QSOs.

<img width="438" height="346" alt="imagen" src="https://github.com/user-attachments/assets/1f652064-2d59-4b3a-9b65-b9941855156e" />

## Automatic ADIF handling

In [Settings → Miscellaneous](Settings#miscellaneous) you can configure:

* **Save ADIF on exit** — automatically export an ADIF backup every time you close KLog.
* **Use this default filename** — always save to the same file rather than asking each time; set the path with **Browse**.
* **Delete always temp ADIF file after uploading QSOs** — KLog creates a temporary ADIF file when uploading to online services (LoTW/eQSL/ClubLog/QRZ.com); enable this to have it removed automatically afterwards.

<img width="1042" height="472" alt="imagen" src="https://github.com/user-attachments/assets/0928b4e6-20ef-4c8a-8987-74d212a3b3fe" />

See also [LoTW](LoTW) (which also supports importing an LoTW-format file directly, via **File → Import from LoTW ...**) and [Logging](Logging).
