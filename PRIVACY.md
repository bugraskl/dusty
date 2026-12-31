# Dusty Privacy Policy

**Application:** Dusty 1.2.0  
**Publisher:** bugraskl

## 1. Data processed by Dusty

Dusty is a local file cleanup and backup tool. It does not require an account.

When scanning the locations you choose, Dusty processes filesystem metadata, including file and folder names, paths, sizes and modification times, to identify cleanup candidates. The scan does not upload or back up file contents.

When you start a backup, Dusty reads the selected file contents and writes them to your chosen destination as files or ZIP archives. Backup paths generally preserve the original directory structure. A symbolic link to a file within a selected folder may cause the linked file's contents to be included in the backup. Directory links are skipped.

## 2. Local settings and logs

Dusty stores preferences on your device in a JSON configuration file. These preferences may include scan directories, the backup destination, exclusions and backup options.

During backup, Dusty creates or appends to `_dusty_log.csv` in the selected destination. This log records operation timestamps, status, original and backup paths, item size, and notes or errors. File names, paths and error details may contain personal information.

## 3. Cloud storage and data transmission

Dusty does not use a developer-operated service to process your files. The application does not send telemetry, analytics, file contents or backup logs to the developer.

Dusty accesses the source and backup destination through the filesystem; it does not directly authenticate with or call a cloud storage provider's API. If you choose a network drive or a cloud-synchronized folder, the operating system or synchronization provider may transfer files, archives and the backup log. Those transfers, storage and access are governed by the provider's own terms and privacy policy.

Dusty's verification checks the backup available at the destination. Depending on the settings and backup format, it verifies file sizes, SHA-256 hashes or ZIP integrity. This local verification does not establish that a cloud synchronization client has completed its upload. Check that the provider has finished syncing before relying on the remote backup.

## 4. Retention and deletion

You control the files and backup locations. Dusty does not automatically expire backups or logs. You can delete backed-up files, ZIP archives, logs and the local configuration file when you no longer need them. For cloud or network copies, use the relevant provider's deletion, recycle bin and retention controls.

If you enable deletion of originals after backup, Dusty attempts to permanently remove the original items after successful local verification. Disable this option if you want to keep the originals. Dusty does not move successfully deleted originals to the Recycle Bin.

## 5. Support and policy updates

For questions about Dusty or this policy, contact the project through [GitHub Issues](https://github.com/bugraskl/dusty/issues). Issues are public; do not include personal file paths, sensitive logs, credentials or private documents.

Material changes to Dusty's data handling will be reflected in this policy.
