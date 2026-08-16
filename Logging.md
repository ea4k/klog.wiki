KLog can keep several independent **logs** (logbooks) in the same database — for example, one per callsign you operate, one per contest, or one per year.

## Switching and managing logs

The active log determines which QSOs appear in the bottom log table and which station callsign/operators are used by default for new QSOs. Logs are created, edited and removed from [Settings → Logs](Settings#logs), where each log has:

* **Station Callsign** used for that log.
* **Date** — the log's start date.
* **Operators** — comma separated list of operators.
* **Comments**.
* A read-only **QSOs** count.

<img width="688" height="176" alt="imagen" src="https://github.com/user-attachments/assets/d366db26-5ffd-49a2-b37d-7f215ae1afbe" />

Removing a log deletes every QSO it contains — KLog asks for confirmation first, so make sure you have exported anything you want to keep (see [ADIF Import / Export](ADIF-Import-Export)).

## The log table

The bottom block of the main window shows the QSOs of the current log (or, when searching, of all logs — see [Search](Search)). You can choose which ADIF fields are shown as columns from the **Log View** page in [Settings → Logs](Settings#logs).

<img width="728" height="323" alt="imagen" src="https://github.com/user-attachments/assets/0c93169b-fca7-4ac2-857e-42cab1107324" />

Click on a QSO row to load it back into the Input Block for viewing or editing.

## Printing and exporting

Use **File → Print Log ...** to print the current log, or **File → Export to ADIF ...** / **Export all logs to ADIF ...** to save it. See [Main Menu](MainMenu) and [ADIF Import / Export](ADIF-Import-Export).
