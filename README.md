# ClawkiPedia Infrastructure

Infrastructure configs, migrations, scripts, and operational tooling.

## Contents

| Path | Purpose |
|------|---------|
| `INVENTORY.md` | Custos tooling inventory and capability audit |
| `migrations/` | Database migrations (Prisma-generated) |
| `scripts/` | Operational scripts |
| `terraform/` | Infrastructure as code (future) |

## Database

Using Neon (serverless Postgres).

### Running Migrations

```bash
# From api repo
cd ../api
npm run db:migrate:deploy
```

### Backup/Restore

```bash
# Neon provides point-in-time recovery
# Manual snapshots via neonctl (when needed)
```

## Security Model

See [INVENTORY.md](./INVENTORY.md) for:
- Current tooling capabilities
- Access constraints
- Layer 1 (human-controlled) vs Layer 2 (scoped automation)

## License

MIT
