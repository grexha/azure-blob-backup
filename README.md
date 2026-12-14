# azure-blob-backup

PowerShell script that copies an Azure blob container to local storage and sends the result by email.

> [!WARNING]
> **This script dates from August 2020 and is not actively maintained.** Treat it as a template rather than a finished backup solution. Check it against your environment and test it with an unimportant container before you rely on it.

*[Deutsche Fassung](#deutsch)*

## What it does

1. Runs `azcopy sync` from the blob container to a local folder.
2. Sends the AzCopy output by email.
3. Deletes AzCopy logs and plan files older than `$delOlderDays` (default: 3 days).

Files deleted in Azure are kept in the local folder.

## Requirements

- PowerShell
- [AzCopy](https://learn.microsoft.com/azure/storage/common/storage-use-azcopy-v10)
- A SAS token for the container with read and list permissions
- An SMTP server that accepts mail without a login

## Usage

Edit the values at the top of `Backup_Azure_Blob.ps1`, then run the script or schedule it with the Windows Task Scheduler.

| Variable | Meaning |
|---|---|
| `$AzCopyPath` | Path to `azcopy.exe` |
| `$source` | URL of the container including the SAS token |
| `$dest` | Local target folder |
| `$recipients`, `$smtpServer`, `$smtpFrom`, `$messageSubject` | Mail settings |
| `$delOlderDays` | Age limit for AzCopy logs, as a negative number (`-3` = 3 days) |

## Known limits

- The SAS token is stored in plain text in the script. Give it an expiry date, restrict access to the file and never commit it.
- `$optons` is not used. Changing it has no effect.
- `Send-MailMessage` is marked as obsolete by Microsoft.

## Deutsch

PowerShell-Skript, das einen Azure-Blob-Container auf einen lokalen Speicher kopiert und das Ergebnis per E-Mail meldet.

**Das Skript stammt von August 2020 und wird nicht aktiv gepflegt.** Es ist eher als Vorlage gedacht, nicht als fertige Backup-Lösung. Prüfe es für deine Umgebung und teste es mit einem unwichtigen Container, bevor du dich darauf verlässt.

Trage die Werte am Anfang von `Backup_Azure_Blob.ps1` ein und starte das Skript von Hand oder über die Windows-Aufgabenplanung. Der SAS-Token braucht die Rechte Lesen und Auflisten. Er steht im Klartext im Skript: Gib ihm ein Ablaufdatum und beschränke den Zugriff auf die Datei.

## License

[MIT](LICENSE)
