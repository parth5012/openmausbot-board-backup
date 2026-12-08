# OpenMausBot Board Backup

This directory contains the essential board configuration files for the OpenMausBot setup.

## Files Tracked

- `config.json` - Bot instances and configurations
- `bots.json` - Bot definitions and settings
- `routines.json` - Automation routines
- `groups.json` - Team/group definitions
- `brief.json` - Bot brief/description
- `team-memory.json` - Shared team memory
- `handed-people.json` - Ownership mappings
- `owner-routines.json` - Owner's routines
- `local-apps.json` - Local app integrations
- `place-inbox.json` - Inbox location
- `default-bot.json` - Default bot settings

## Restoring

To restore this setup on a new machine:

```bash
# Clone this repo to ~/.openmausbot
git clone <repo-url> ~/.openmausbot

# Or copy files manually
cp /path/to/backup/*.json ~/.openmausbot/
```

## Notes

- Sensitive files (.env, credentials, databases, logs) are NOT tracked
- Runtime state files are excluded
- Always copy credentials from your secure password manager to the new machine