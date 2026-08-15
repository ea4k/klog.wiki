The first time you start KLog, a **Setup Wizard** ("Welcome to KLog!") walks you through the minimum configuration needed before you can start logging.

[ADD SCREENSHOT HERE: the "Welcome to KLog!" wizard welcome page]

The wizard explains: *"Before you can start using KLog, you will be asked to: enter your callsign, CQ zone, etc. and main configuration."* It also reminds you that KLog is free software, and that it supports QSL management, import and export of ADIF and Cabrillo file formats, and many other features.

## 1. License acknowledgement

The wizard shows the KLog license information and asks you to **Acknowledge** that you accept the terms before continuing ("Acknowledge to the terms of the license").

[ADD SCREENSHOT HERE: license acknowledgement page of the wizard]

## 2. Database type: file or memory

You are asked to choose how KLog stores its database:

* **Run KLog DB in a file** — recommended for day-to-day logging. Your logbook is saved to disk (`logbook.dat`) and persists between sessions.
* **Run KLog DB in memory** — recommended for contest logging. Faster, but nothing is saved to disk automatically; make sure to export your log (ADIF/Cabrillo) before closing KLog if you use this mode.

[ADD SCREENSHOT HERE: "File or Memory" wizard page]

## 3. Country (DXCC entity) data download

KLog needs the DX entities database (`cty.csv`) to identify the country/entity of the stations you work, show award status, etc. The wizard offers to **Download** this data now.

[ADD SCREENSHOT HERE: "KLog needs country data..." wizard page with the Download button]

Click **Download** to fetch it immediately (recommended), or **Ignore** to skip this step and do it later from [Settings → World / Entity Editor](Settings#world--entity-editor).

## 4. Station data

Finally, enter your callsign, locator, CQ/ITU zone and other basic station information. This is the same data you can review and change later in [Settings → User Data & Station Profile](Settings#user-data--station-profile) or [Station Profiles](Station-Profiles).

[ADD SCREENSHOT HERE: wizard page for entering callsign, locator, CQ/ITU zone]

Once you finish the wizard, KLog opens the main window and you are ready to [enter your first QSO](Entering-a-QSO). You can revisit any of these settings at any time from the **Setup** dialog — see [Settings](Settings).
