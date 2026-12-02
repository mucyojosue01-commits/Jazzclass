# Jazzclass — Supabase backup status

Supabase project ref: `nsuejztgfgcpnqvlbivm`
Region: `eu-west-3`
Status checked: 2026-12-02

**No database backup was exported.** The connected Supabase account reports this project as `INACTIVE`, so database/table access is unavailable. This folder is only a status marker to prevent accidental deletion being mistaken for a completed backup.

Before deleting the Supabase project:
1. Restore/unpause the project in Supabase.
2. Export and verify PostgreSQL schema and table data.
3. Export Auth configuration/users using a secure method.
4. Download Storage objects and record bucket configuration.
5. Save Edge Function source and required configuration (never commit secrets).
6. Verify the backup can be restored.

Do not delete this Supabase project based on this placeholder.
