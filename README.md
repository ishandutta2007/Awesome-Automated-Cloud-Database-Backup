<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Automated Cloud Database Backup Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Automated-Cloud-Database-Backup/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Automated-Cloud-Database-Backup?style=flat-square" alt="GitHub Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗄️ Awesome Automated Cloud Database Backup

> **Top Automated Cloud Database Backup, Continuous WAL Archiving, Point-in-Time Recovery (PITR) & Disaster Recovery Tools (Open-Source & SaaS)** 🌟 Star if you find this useful! 🌟

A curated, SEO-indexed directory of the best **open-source automated cloud database backup** & **disaster recovery** software, **continuous WAL archiving & Point-in-Time Recovery (PITR)** engines for **PostgreSQL**, **MySQL / MariaDB**, **MongoDB**, **Redis**, and **ClickHouse**, **Kubernetes cloud-native backup & database operators** (Velero, CloudNativePG, KubeBlocks), **encrypted S3 / object-storage deduplicating backup tools**, **copy-on-write database branching engines**, and **commercial SaaS backup platforms**.

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [🐘 PostgreSQL Automated Backup, WAL Archiving & Point-in-Time Recovery (PITR)](#-postgresql-automated-backup-wal-archiving--point-in-time-recovery-pitr)
  - [🐬 MySQL / MariaDB / Vitess Automated Backup & Snapshots](#-mysql--mariadb--vitess-automated-backup--snapshots)
  - [🍃 MongoDB, Redis, ClickHouse & NoSQL Automated Backup Engines](#-mongodb-redis-clickhouse--nosql-automated-backup-engines)
  - [☸️ Kubernetes Database Operators & Cluster Disaster Recovery](#️-kubernetes-database-operators--cluster-disaster-recovery)
  - [🔐 Multi-Database Backup Orchestrators & Encrypted Cloud Storage Sync](#-multi-database-backup-orchestrators--encrypted-cloud-storage-sync)
  - [🌿 Copy-on-Write Database Branching & Instant Clone Engines](#-copy-on-write-database-branching--instant-clone-engines)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

### 🐘 PostgreSQL Automated Backup, WAL Archiving & Point-in-Time Recovery (PITR)

* [pgBackRest](https://pgbackrest.org) [![GitHub Stars](https://img.shields.io/github/stars/pgbackrest/pgbackrest?style=social&color=white)](https://github.com/pgbackrest/pgbackrest/stargazers) - Reliable, easy-to-use open-source backup and restore solution for PostgreSQL capable of scaling up to the largest multi-terabyte databases with parallel compression, encryption, and PITR. ([Source Code](https://github.com/pgbackrest/pgbackrest))
* [WAL-G](https://github.com/wal-g/wal-g) [![GitHub Stars](https://img.shields.io/github/stars/wal-g/wal-g?style=social&color=white)](https://github.com/wal-g/wal-g/stargazers) - High-performance archival and restoration tool written in Go for PostgreSQL, MySQL/MariaDB, and MongoDB streaming compressed/encrypted backups directly to S3, GCS, and Azure Blob.
* [Barman (Backup and Recovery Manager)](https://pgbarman.org) [![GitHub Stars](https://img.shields.io/github/stars/EnterpriseDB/barman?style=social&color=white)](https://github.com/EnterpriseDB/barman/stargazers) - Open-source administration tool for disaster recovery of PostgreSQL servers in business-critical environments supporting remote backups, WAL streaming, and PITR. ([Source Code](https://github.com/EnterpriseDB/barman))
* [pgBackWeb](https://github.com/eduardolat/pgbackweb) [![GitHub Stars](https://img.shields.io/github/stars/eduardolat/pgbackweb?style=social&color=white)](https://github.com/eduardolat/pgbackweb/stargazers) - Effortless PostgreSQL backups with a user-friendly web interface, scheduled backups, S3/local storage destinations, and instant restore monitoring.
* [Postgres-Backup-S3 / Prodrigestivill](https://github.com/prodrigestivill/docker-postgres-backup-local) [![GitHub Stars](https://img.shields.io/github/stars/prodrigestivill/docker-postgres-backup-local?style=social&color=white)](https://github.com/prodrigestivill/docker-postgres-backup-local/stargazers) - Lightweight, battle-tested Docker automation for scheduled `pg_dump` backups with rotation and S3/remote storage sync.

### 🐬 MySQL / MariaDB / Vitess Automated Backup & Snapshots

* [Vitess VTOrc & Backup Engines](https://vitess.io) [![GitHub Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers) - Built-in automated backup, shard snapshot, and point-in-time recovery subsystem powering distributed MySQL clusters (open-source core behind PlanetScale). ([Source Code](https://github.com/vitessio/vitess))
* [mydumper & myloader](https://github.com/mydumper/mydumper) [![GitHub Stars](https://img.shields.io/github/stars/mydumper/mydumper?style=social&color=white)](https://github.com/mydumper/mydumper/stargazers) - High-performance multi-threaded logical backup and restore toolset for MySQL and MariaDB offering consistent snapshots and Zstandard compression.
* [Percona XtraBackup](https://percona.com) [![GitHub Stars](https://img.shields.io/github/stars/percona/percona-xtrabackup?style=social&color=white)](https://github.com/percona/percona-xtrabackup/stargazers) - Open-source, non-blocking hot backup utility for MySQL, Percona Server, and MariaDB supporting incremental backups, streaming to S3, and point-in-time recovery. ([Source Code](https://github.com/percona/percona-xtrabackup))

### 🍃 MongoDB, Redis, ClickHouse & NoSQL Automated Backup Engines

* [clickhouse-backup](https://github.com/Altinity/clickhouse-backup) [![GitHub Stars](https://img.shields.io/github/stars/Altinity/clickhouse-backup?style=social&color=white)](https://github.com/Altinity/clickhouse-backup/stargazers) - Easy ClickHouse backup and restore tool with support for incremental backups and direct upload/download to S3, GCS, Azure, and SFTP.
* [mgob](https://github.com/stefanprodan/mgob) [![GitHub Stars](https://img.shields.io/github/stars/stefanprodan/mgob?style=social&color=white)](https://github.com/stefanprodan/mgob/stargazers) - Open-source MongoDB backup automation agent written in Go featuring scheduled `mongodump`, retention policies, S3/GCS/SFTP uploads, and Slack/email alerts.
* [Percona Backup for MongoDB (PBM)](https://percona.com) [![GitHub Stars](https://img.shields.io/github/stars/percona/percona-backup-mongodb?style=social&color=white)](https://github.com/percona/percona-backup-mongodb/stargazers) - Distributed, low-impact open-source backup solution for MongoDB sharded clusters and replica sets supporting physical/logical backups and PITR to S3-compatible storage. ([Source Code](https://github.com/percona/percona-backup-mongodb))
* [RIOT (Redis Input/Output Tools)](https://redis.github.io/riot/) [![GitHub Stars](https://img.shields.io/github/stars/redis-developer/riot?style=social&color=white)](https://github.com/redis-developer/riot/stargazers) - Open-source data migration and backup utility for Redis and Valkey supporting live replication and JSON/RDB snapshots to cloud object storage. ([Source Code](https://github.com/redis-developer/riot))

### ☸️ Kubernetes Database Operators & Cluster Disaster Recovery

* [Velero](https://velero.io) [![GitHub Stars](https://img.shields.io/github/stars/vmware-tanzu/velero?style=social&color=white)](https://github.com/vmware-tanzu/velero/stargazers) - Industry-standard open-source tool to safely backup and restore, perform disaster recovery, and migrate Kubernetes cluster resources and persistent database volumes. ([Source Code](https://github.com/vmware-tanzu/velero))
* [CloudNativePG](https://cloudnative-pg.io) [![GitHub Stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers) - CNCF open-source Kubernetes operator for PostgreSQL featuring continuous WAL archiving to object storage, volume snapshots, scheduled backups, and automated PITR recovery. ([Source Code](https://github.com/cloudnative-pg/cloudnative-pg))
* [Zalando Postgres Operator](https://github.com/zalando/postgres-operator) [![GitHub Stars](https://img.shields.io/github/stars/zalando/postgres-operator?style=social&color=white)](https://github.com/zalando/postgres-operator/stargazers) - Production-hardened Kubernetes operator automating PostgreSQL provisioning, Spilo/WAL-G S3 backups, and point-in-time cloning.
* [KubeBlocks](https://kubeblocks.io) [![GitHub Stars](https://img.shields.io/github/stars/apecloud/kubeblocks?style=social&color=white)](https://github.com/apecloud/kubeblocks/stargazers) - Open-source Kubernetes operator providing unified automated backups, PITR, and disaster recovery across PostgreSQL, MySQL, MongoDB, Redis, and Qdrant. ([Source Code](https://github.com/apecloud/kubeblocks))
* [K8up](https://k8up.io) [![GitHub Stars](https://img.shields.io/github/stars/k8up-io/k8up?style=social&color=white)](https://github.com/k8up-io/k8up/stargazers) - CNCF open-source Kubernetes backup operator built on Restic for automated PVC, application, and database backups to S3. ([Source Code](https://github.com/k8up-io/k8up))

### 🔐 Multi-Database Backup Orchestrators & Encrypted Cloud Storage Sync

* [Rclone](https://rclone.org) [![GitHub Stars](https://img.shields.io/github/stars/rclone/rclone?style=social&color=white)](https://github.com/rclone/rclone/stargazers) - Indispensable open-source command-line program for syncing, encrypting, and managing database backup archives across 70+ cloud storage providers. ([Source Code](https://github.com/rclone/rclone))
* [Restic](https://restic.net) [![GitHub Stars](https://img.shields.io/github/stars/restic/restic?style=social&color=white)](https://github.com/restic/restic/stargazers) - Fast, secure, deduplicating open-source backup program supporting `stdin` database dump streaming (`pg_dump`, `mysqldump`) directly into encrypted AWS S3, Backblaze B2, and GCS buckets. ([Source Code](https://github.com/restic/restic))
* [Kopia](https://kopia.io) [![GitHub Stars](https://img.shields.io/github/stars/kopia/kopia?style=social&color=white)](https://github.com/kopia/kopia/stargazers) - Fast, open-source cross-platform backup and snapshot tool featuring client-side encryption, deduplication, compression, and a web GUI for database backup directories. ([Source Code](https://github.com/kopia/kopia))
* [BorgBackup](https://borgbackup.org) [![GitHub Stars](https://img.shields.io/github/stars/borgbackup/borg?style=social&color=white)](https://github.com/borgbackup/borg/stargazers) - Deduplicating, authenticated, and encrypted archiver widely used for efficient daily/hourly database dump snapshots. ([Source Code](https://github.com/borgbackup/borg))
* [Databasus (formerly Postgresus)](https://databasus.com) [![GitHub Stars](https://img.shields.io/github/stars/databasus/databasus?style=social&color=white)](https://github.com/databasus/databasus/stargazers) - Modern, self-hosted open-source database backup management tool with a web UI, scheduled backups, encryption, S3/Google Drive/SFTP destinations, and Telegram/Slack alerts. ([Source Code](https://github.com/databasus/databasus))

### 🌿 Copy-on-Write Database Branching & Instant Clone Engines

* [Dolt](https://dolthub.com) [![GitHub Stars](https://img.shields.io/github/stars/dolthub/dolt?style=social&color=white)](https://github.com/dolthub/dolt/stargazers) - Open-source SQL database with Git-style branching, diffing, cloning, and full commit history for instant point-in-time rollback. ([Source Code](https://github.com/dolthub/dolt))
* [Neon (Open-Source Serverless Postgres)](https://neon.tech) [![GitHub Stars](https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white)](https://github.com/neondatabase/neon/stargazers) - Open-source storage engine enabling instant copy-on-write database branching, bottomless S3 history, and point-in-time recovery without duplicating data. ([Source Code](https://github.com/neondatabase/neon))
* [Database Lab Engine (Postgres.ai)](https://postgres.ai) [![GitHub Stars](https://img.shields.io/github/stars/postgres-ai/database-lab-engine?style=social&color=white)](https://github.com/postgres-ai/database-lab-engine/stargazers) - Open-source thin-cloning tool powered by ZFS/LVM that creates instant, multi-terabyte PostgreSQL database clones in seconds for testing and recovery verification. ([Source Code](https://github.com/postgres-ai/database-lab-engine))

---

## ☁️ SaaS / Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The cloud backup, recovery software, and Disaster Recovery-as-a-Service (DRaaS) market is estimated at **$7B–$14B+** (growing at 15%–25% CAGR) driven by ransomware resilience and multi-cloud database adoption. The sector has a **dual structure**: **moderately concentrated at the enterprise top** (led by Veeam, Commvault, Rubrik, Cohesity, and hyperscalers like AWS), while **fragmented in specialized cloud-database and developer-native tiers** (such as serverless Postgres and MySQL branching platforms).

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [AWS Backup](https://amazon.com) | Fully managed, policy-based backup service centralizing and automating data protection across Amazon RDS, Aurora, DynamoDB, DocumentDB, Neptune, and EFS. | **$0.05/GB-month** (EBS/EFS warm), **$0.095/GB-month** (RDS), **$0.10/GB-month** (DynamoDB); Cold storage from **$0.01/GB-month** (90-day min) | **No dedicated AWS Backup free tier**; underlying services (e.g., RDS/EBS) include limited native snapshot allotments, though air-gapped vaults bill from GB 1 | **~$2T+ Market Cap** (Amazon / AWS ~$100B+ ARR) |
| [MongoDB Atlas Automated Backup & Continuous Cloud Backup](https://mongodb.com) | Managed multi-cloud backup service offering continuous oplog capture, point-in-time recovery, cross-region snapshot distribution, and one-click cluster restores. | **$0.10/day** ($3/mo cap) for M0 daily snapshots; **Flex** from **$8–$30/mo** (~$0.011/hr); **M10** dedicated from **~$58/mo** ($0.08/hr) + per-GB snapshot storage | **Free forever (M0):** 512 MB storage, shared RAM/vCPU; optional daily backup (retains last 4 snapshots) costs $0.10/day (no PITR) | **~$24B–$27B Market Cap** (FY26 Rev ~$2.5B) |
| [Veeam Data Platform & Veeam Kasten](https://veeam.com) | Enterprise backup, disaster recovery, and Kubernetes data protection platform offering application-consistent snapshots and immutable ransomware-proof storage. | **Foundation:** **~$1,550/year** per 10-workload pack (~$155/workload/yr); **Advanced:** ~$1,890/yr; **Premium:** ~$2,275/yr | **30-day full-feature free trial** (Data Platform); **Community Edition** free forever up to **10 workloads**; **Kasten K10 Free** up to **50 nodes for 30 days**, then **5 nodes forever** (60-day Enterprise trial up to 500 nodes) | **~$15B Valuation** (2026 Rev ~$2.1B–$2.2B) |
| [Supabase Automated Backups & PITR](https://supabase.com) | Managed Postgres development platform offering scheduled daily backups and continuous Write-Ahead Log (WAL) Point-in-Time Recovery down to the second. | **Pro:** **$25/month** per org; **PITR add-on** starts at **$100/month** per project (7-day retention); **Team:** $599/month | **Free forever:** 2 active projects, 500 MB DB, 1 GB file storage, 5 GB egress, 50K MAUs, pauses after 7 days inactivity; **no backups/PITR included** | **~$10.5B–$11B Valuation** (2026 Series F) |
| [Cohesity DataProtect](https://cohesity.com) | AI-powered enterprise data security and backup management platform protecting cloud databases, VMs, and SaaS workloads with rapid mass restore. | **DataProtect as a Service:** **~$200–$500+/TB/year** (AWS Marketplace bundles from **~$29,100/year** for 10 BETB); Software-only ~$150–$400/TB/yr | **30-day free trial** for Cohesity DataProtect as a Service (DPaaS / BaaS) | **~$7B–$8B Valuation** (Pro forma Rev ~$1.7B–$2.0B) |
| [Rubrik Security Cloud](https://rubrik.com) | Zero-trust data security and cloud backup platform offering immutable database snapshots, automated ransomware recovery, and sensitive data discovery. | **Foundation Edition:** **~$130/BETB/month** (~$1,560/BETB/yr, 3-year min commitment); typical entry contracts ~$68,000/yr | **No open-ended free trial** for core platform (sales-led PoC/demo); **30-day free trial** available for scoped add-ons (e.g., Rubrik Security Cloud for Salesforce) | **Public (NYSE: RBRK)** (FY26 Rev ~$1.31B, FY27 guidance ~$1.73B) |
| [Commvault Cloud](https://commvault.com) | Enterprise cyber resilience and data protection platform delivering automated cloud database backups, air-gapped recovery, and compliance governance. | **Databases / File & Object:** **$58.50–$90+/TB/month**; **M365:** $1.70–$4.50/user/mo; **VMs:** ~$98/VM/yr | **30-day free trial** (no credit card required; 30,000 trial credits on AWS/Azure marketplaces) | **~$5.9B–$6.7B Market Cap** (FY26 Rev ~$1.18B) |
| [Neon Branching & Time Travel](https://neon.tech) | Serverless Postgres platform featuring instant copy-on-write database branches, configurable point-in-time restore windows, and zero-cost branch resets. | **Launch / Scale:** Usage-based starting around **$19/month** (compute + storage) | **Free forever:** 100 projects, 1 GB storage/project (20 GB total), 100 CU-hours/mo, 10 branches/project, **6 hours PITR history**, 1 manual snapshot/project, scales to zero after 5 min | **~$1B Valuation** (Acquired by Databricks, May 2025) |
| [PlanetScale Automated Backups & Branching](https://planetscale.com) | Managed Vitess-powered MySQL platform providing automated daily backups, non-blocking schema branching, and point-in-time recovery. | **Base Plan:** **$5/month** (single-node dev/low-traffic); **3-node HA:** **$15/month** | **No free tier or free trial** (legacy free Hobby tier retired; paid subscription required from creation) | **~$500M+ Valuation** (Private venture valuation) |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Automated-Cloud-Database-Backup&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Automated-Cloud-Database-Backup&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome Automated Cloud Database Backup**! 🙏

If this curated list helped you discover the right backup, WAL archiving, or disaster recovery tool, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite open-source backup tools
- 📢 **Sharing** it with your DevOps, SRE, and database engineering teams
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.
