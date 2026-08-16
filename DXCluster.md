KLog includes a built-in **DX Cluster** client (a **Cluster** tab in the Bottom Block) plus a **DX Assistant** panel that filters and scores incoming spots against your log.

Before connecting, configure at least one cluster server in [Settings → DX Cluster](Settings#dx-cluster).

## Connecting

1. Enter your callsign in the box provided ("Enter your callsign to connect to the cluster") and click **Connect**.
2. KLog shows connection progress ("Trying to connect to the server", "Connected to server") in the cluster window.
3. Type cluster commands in the command line and click **Send** (or press Enter); **Clear** empties the command line.
4. **Disconnect** to close the session.

<img width="1151" height="242" alt="imagen" src="https://github.com/user-attachments/assets/1fd5238f-56bd-4525-bef9-97f082d36c81" />

If the connection fails, KLog reports the host/port problem (e.g. "The host was not found") — double-check the server address configured in [Settings → DX Cluster](Settings#dx-cluster).

## DX Assistant

Enable **DX Assistant** ([Settings → DX Cluster](Settings#dx-cluster)) to get a filterable, scored table of spots, sourced from your DX Cluster connection and/or from **WSJT-X** (via the [UDP integration](WSJT-Integration)):

* **Filters**: **Bands**, **Columns** to show/hide, **Follow my band** (only show spots on your current band), age of the spot, and per-callsign hide/show ("Hide this spot" / "Hide these callsigns for the rest of the session").
* Columns include **DX Call**, **Freq (kHz)**, **Mode**, **Country**, **DXCC**, **CQ**, **Spotter**, **Source**, **Age**, **Status** (worked/needed/ATNO), **Score**, **MW Rank** (ClubLog Most Wanted rank, if enabled).
* Per-spot actions (right-click or toolbar): **QSY to this freq** (tune the radio via Hamlib), **Fill the QSO entry form with this spot**, **Log this QSO** immediately, **Copy Callsign**, **Look up on QRZ.com** / **Check in QRZ.com**, **Show to map** / **Plot the spots currently shown on the map**.
* **Refresh**, **Reset all**, **Clear all**, and **Score every spot again against your log** (Score button) to recompute status after logging new QSOs.
* Summary indicators: **Most active band**, **The band where you have the most to gain, based on your log**, **Number spots**.

<img width="385" height="358" alt="imagen" src="https://github.com/user-attachments/assets/3939b506-34d1-4001-8ae9-7672c13331af" />

## Map

Spots can be plotted on the world map (**Show Map**, in the [Main Menu](MainMenu) Tools menu, or **Send DX Spots to the map** in settings), useful to visualize propagation.

<img width="501" height="484" alt="imagen" src="https://github.com/user-attachments/assets/1aa83870-04d2-4c63-9c52-569e2c310305" />

See also [Radio Interfaces](Radio-Interfaces) for the Hamlib "QSY to this freq" behavior, and [WSJT-X / UDP Integration](WSJT-Integration) for feeding WSJT-X spots into the assistant.
