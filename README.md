# Awesome-Automated-Cloud-Database-Backup

# Awesome Automated Cloud Database Backup [![Awesome](https://awesome.re)](https://awesome.re)

Top Automated Cloud Database Backup (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source automated cloud database backup & disaster recovery software, continuous WAL archiving & Point-in-Time Recovery (PITR) engines for PostgreSQL, MySQL, and MongoDB, Kubernetes cloud-native backup & database operators (Velero / CloudNativePG / KubeBlocks), encrypted S3/object-storage deduplicating backup tools, copy-on-write database branching engines, and commercial SaaS backup platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [PostgreSQL Automated Backup, WAL Archiving & Point-in-Time Recovery (PITR)](#postgresql-automated-backup-wal-archiving--point-in-time-recovery-pitr)
  - [MySQL / MariaDB / Vitess Automated Backup & Snapshots](#mysql--mariadb--vitess-automated-backup--snapshots)
  - [MongoDB, Redis & NoSQL Automated Backup Engines](#mongodb-redis--nosql-automated-backup-engines)
  - [Kubernetes Database Operators & Cluster Disaster Recovery (Velero / CloudNativePG)](#kubernetes-database-operators--cluster-disaster-recovery-velero--cloudnativepg)
  - [Multi-Database Backup Orchestrators & Encrypted Cloud Storage Sync](#multi-database-backup-orchestrators--encrypted-cloud-storage-sync)
  - [Copy-on-Write Database Branching & Instant Clone Engines (Neon / Dolt)](#copy-on-write-database-branching--instant-clone-engines-neon--dolt)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### PostgreSQL Automated Backup, WAL Archiving & Point-in-Time Recovery (PITR)

* [pgBackRest](https://pgbackrest.org) - Reliable, easy-to-use open-source backup and restore solution for PostgreSQL capable of scaling up to the largest multi-terabyte databases with parallel compression, encryption, and PITR. ([Source Code](https://github.com))
* [Barman (Backup and Recovery Manager)](https://pgbarman.org) - Open-source administration tool for disaster recovery of PostgreSQL servers in business-critical environments supporting remote backups, WAL streaming, and PITR. ([Source Code](https://github.com))
* [WAL-G](https://github.com) - High-performance archival and restoration tool written in Go for PostgreSQL, MySQL/MariaDB, and MongoDB streaming compressed/encrypted backups directly to S3, GCS, and Azure Blob.
* [Postgres-Backup-S3 / Prodrigestivill](https://github.com) - Lightweight, battle-tested Docker automation for scheduled `pg_dump` backups with rotation and S3/remote storage sync.

### MySQL / MariaDB / Vitess Automated Backup & Snapshots

* [Percona XtraBackup](https://percona.com) - Open-source, non-blocking hot backup utility for MySQL, Percona Server, and MariaDB supporting incremental backups, streaming to S3, and point-in-time recovery. ([Source Code](https://github.com))
* [mydumper & myloader](https://github.com) - High-performance multi-threaded logical backup and restore toolset for MySQL and MariaDB offering consistent snapshots and Zstandard compression.
* [Vitess VTOrc & Backup Engines](https://vitess.io) - Built-in automated backup, shard snapshot, and point-in-time recovery subsystem powering distributed MySQL clusters (open-source core behind PlanetScale). ([Source Code](https://github.com))

### MongoDB, Redis & NoSQL Automated Backup Engines

* [Percona Backup for MongoDB (PBM)](https://percona.com) - Distributed, low-impact open-source backup solution for MongoDB sharded clusters and replica sets supporting physical/logical backups and PITR to S3-compatible storage. ([Source Code](https://github.com))
* [mgob](https://github.com) - Open-source MongoDB backup automation agent written in Go featuring scheduled `mongodump`, retention policies, S3/GCS/SFTP uploads, and Slack/email alerts.
* [RIOT (Redis Input/Output Tools)](https://github.io) - Open-source data migration and backup utility for Redis and Valkey supporting live replication and JSON/RDB snapshots to cloud object storage. ([Source Code](https://github.com))

### Kubernetes Database Operators & Cluster Disaster Recovery (Velero / CloudNativePG)

* [CloudNativePG](https://cloudnative-pg.io) - CNCF open-source Kubernetes operator for PostgreSQL featuring continuous WAL archiving to object storage, volume snapshots, scheduled backups, and automated PITR recovery. ([Source Code](https://github.com))
* [Velero](https://velero.io) - Industry-standard open-source tool to safely backup and restore, perform disaster recovery, and migrate Kubernetes cluster resources and persistent database volumes. ([Source Code](https://github.com))
* [KubeBlocks](https://kubeblocks.io) - Open-source Kubernetes operator providing unified automated backups, PITR, and disaster recovery across PostgreSQL, MySQL, MongoDB, Redis, and Qdrant. ([Source Code](https://github.com))
* [K8up](https://k8up.io) - CNCF open-source Kubernetes backup operator built on Restic for automated PVC, application, and database backups to S3. ([Source Code](https://github.com))
* [Zalando Postgres Operator](https://github.com) - Production-hardened Kubernetes operator automating PostgreSQL provisioning, Spilo/WAL-G S3 backups, and point-in-time cloning.

### Multi-Database Backup Orchestrators & Encrypted Cloud Storage Sync

* [Databasus (formerly Postgresus)](https://databasus.com) - Modern, self-hosted open-source database backup management tool with a web UI, scheduled backups, encryption, S3/Google Drive/SFTP destinations, and Telegram/Slack alerts. ([Source Code](https://github.com))
* [Restic](https://restic.net) - Fast, secure, deduplicating open-source backup program supporting `stdin` database dump streaming (`pg_dump`, `mysqldump`) directly into encrypted AWS S3, Backblaze B2, and GCS buckets. ([Source Code](https://github.com))
* [Kopia](https://kopia.io) - Fast, open-source cross-platform backup and snapshot tool featuring client-side encryption, deduplication, compression, and a web GUI for database backup directories. ([Source Code](https://github.com))
* [BorgBackup](https://borgbackup.org) - Deduplicating, authenticated, and encrypted archiver widely used for efficient daily/hourly database dump snapshots. ([Source Code](https://github.com))
* [Rclone](https://rclone.org) - Indispensable open-source command-line program for syncing, encrypting, and managing database backup archives across 70+ cloud storage providers. ([Source Code](https://github.com))

### Copy-on-Write Database Branching & Instant Clone Engines (Neon / Dolt)

* [Neon (Open-Source Serverless Postgres)](https://neon.tech) - Open-source storage engine enabling instant copy-on-write database branching, bottomless S3 history, and point-in-time recovery without duplicating data. ([Source Code](https://github.com))
* [Dolt](https://dolthub.com) - Open-source SQL database with Git-style branching, diffing, cloning, and full commit history for instant point-in-time rollback. ([Source Code](https://github.com))
* [Database Lab Engine (Postgres.ai)](https://postgres.ai) - Open-source thin-cloning tool powered by ZFS/LVM that creates instant, multi-terabyte PostgreSQL database clones in seconds for testing and recovery verification. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [MongoDB Atlas Automated Backup & Continuous Cloud Backup](https://mongodb.com) - Managed multi-cloud backup service offering continuous oplog capture, point-in-time recovery, cross-region snapshot distribution, and one-click cluster restores.
* [Veeam Data Platform & Veeam Kasten](https://veeam.com) - Enterprise backup, disaster recovery, and Kubernetes data protection platform offering application-consistent snapshots and immutable ransomware-proof storage.
* [Commvault Cloud](https://commvault.com) - Enterprise cyber resilience and data protection platform delivering automated cloud database backups, air-gapped recovery, and compliance governance.
* [Cohesity DataProtect](https://cohesity.com) - AI-powered enterprise data security and backup management platform protecting cloud databases, VMs, and SaaS workloads with rapid mass restore.
* [Rubrik Security Cloud](https://rubrik.com) - Zero-trust data security and cloud backup platform offering immutable database snapshots, automated ransomware recovery, and sensitive data discovery.
* [AWS Backup](https://amazon.com) - Fully managed, policy-based backup service centralizing and automating data protection across Amazon RDS, Aurora, DynamoDB, DocumentDB, Neptune, and EFS.
* [Neon Branching & Time Travel](https://neon.tech) - Serverless Postgres platform featuring instant copy-on-write database branches, configurable point-in-time restore windows, and zero-cost branch resets.
* [PlanetScale Automated Backups & Branching](https://planetscale.com) - Managed Vitess-powered MySQL platform providing automated daily backups, non-blocking schema branching, and point-in-time recovery.
* [Supabase Automated Backups & PITR](https://supabase.com) - Managed Postgres development platform offering scheduled daily backups and continuous Write-Ahead Log (WAL) Point-in-Time Recovery down to the second.
