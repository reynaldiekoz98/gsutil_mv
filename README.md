# gsutil mv: Back Up Database Dumps to Google Cloud Storage

A Bash script that finds backup files and moves them to a **Google Cloud Storage (GCS) bucket** with `gsutil -m mv`. It is meant to run from **cron**, and it logs start and end times and removes its temporary file list when done.

**Keywords:** gsutil, google cloud storage, gcs, database backup, bash, cron

## How it works
1. Lists the files to back up (`find`) into a file list.
2. Streams the list to `gsutil -m mv -I gs://<bucket>` for a parallel move.
3. Deletes the file list.

## Requirements
- Google Cloud SDK (`gsutil`)
- A Google Cloud service account with write access to the bucket

## Setup
Edit `sourcedir`, `filename` and `gs://Destinationbucket` in `gstuils mv.sh`, then schedule it with cron.


---

> **Note:** This repository was migrated from an older GitHub account. Review credentials, secrets, variables, CI/CD settings, hardcoded paths and endpoints before using it.
