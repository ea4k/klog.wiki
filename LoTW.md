KLog integrates with **ARRL's Logbook of The World (LoTW)** to upload your QSOs for confirmation and download confirmations back into your log.

## Requirements

LoTW uploads/downloads are done through ARRL's **TQSL** (TrustedQSL) signing software, which you must install separately from [https://lotw.arrl.org](https://lotw.arrl.org) and configure with your LoTW certificate for your callsign.

## Configuration

In [Settings → Online Services (eLog)](Settings#online-services-elog), LoTW tab:

* **LoTW user** — your LoTW username.
* **LoTW password**.
* **Use TQSL** and **TQSL path** — point KLog to your installed TQSL executable.
* Select the default option for new QSOs in LoTW (e.g. whether new QSOs are queued to be sent by default).

[ADD SCREENSHOT HERE: LoTW tab of the Online Services settings page, with user/password and TQSL path fields]

## Uploading QSOs

From **Tools → LoTW tools ...** ([Main Menu](MainMenu)):

* **Queue all the QSOs to be uploaded** (or queue just the non-sent ones in the current log) marks QSOs for the next upload.
* KLog calls TQSL to sign and submit the queued QSOs.
* **Mark all queued QSOs as sent to LoTW** once the upload succeeds.

[ADD SCREENSHOT HERE: LoTW tools submenu with the queue/upload actions]

## Downloading confirmations

Still under **Tools → LoTW tools ...**:

* **Download from LoTW ...** — download new confirmations since your last download.
* **Download the full log from LoTW ...** — download your complete confirmation history.
* **File → Import from LoTW ...** ([Main Menu](MainMenu)) imports an LoTW-format report file directly, if you downloaded it manually from the LoTW website instead.

[ADD SCREENSHOT HERE: LoTW download dialog / progress window]

Downloaded confirmations update the **LoTW Sent** / **LoTW Rec** status and dates shown in the QSO's LoTW tab (see [Entering a QSO](Entering-a-QSO)) and feed the [Awards](Awards) and [Statistics](Statistics) confirmed counts.
