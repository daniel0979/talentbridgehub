# TalentBridgeHub database files

`talentbridgehub-database-sanitized.sql` is a public-safe schema export generated from the managed TiDB/MySQL database. It contains table definitions, indexes, and relationships only. It does not contain live users, passwords, resumes, profile photos, messages, reviews, or other private records.

## Restore the schema locally

Create an empty MySQL-compatible database and run:

```bash
mysql -u YOUR_USER -p YOUR_DATABASE < database/talentbridgehub-database-sanitized.sql
```

The live application data is intentionally not stored in this public repository. The complete live export is kept separately because it includes private personal data and account-related fields. Media files are stored in managed object storage and are referenced by paths in the database rather than embedded as repository files.
