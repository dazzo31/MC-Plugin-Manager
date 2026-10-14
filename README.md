# MC-Plugin-Manager

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?style=flat&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/dazzo31)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-dazzo31-orange?style=flat&logo=buymeacoffee&logoColor=white)](https://buymeacoffee.com/dazzo31)
A Node.js based plugin manager to help check and update plugins for multiple different servers.

This is still work in progress with things subject to change.

## Features
- ✅ Automatic plugin indexing from your server's plugins folder
- ✅ Version checking and update detection
- ✅ Download plugins from multiple sources:
  - **Spigot** (via Spiget API)
  - **Modrinth** API
  - **GitHub** Releases and Tags
- ✅ Multi-server support
- ✅ Filter plugins by Minecraft version compatibility

## Supported Platforms
- **Server Types**: Paper, Spigot (Velocity and Bungee planned)
- **Plugin Sources**: Spigot, Modrinth, GitHub

## Requirements 
[Node JS 18](https://nodejs.org/en/download)
or
```powershell
# Download and install fnm:
winget install Schniz.fnm
# Download and install Node.js:
fnm install 18
# Verify the Node.js version:
node -v # Should print "v18.20.8".
# Verify npm version:
npm -v # Should print "10.8.2".
```
## Setup
1. Download source code or clone the repository
2. Install dependencies: `npm i`
3. Configure your server in `config.json`:
   ```json
   {
     "SelectedServer": 0,
     "servers": [
       {
         "name": "Main Server",
         "folderPath": "D:/MinecraftServer/",
         "ServerType": "Paper",
         "ServerVersion": "1.21.5"
       }
     ]
   }
   ```
4. Run with `node index.js`
5. Use the `index` command to scan your plugins folder

## Available Commands

| Command | Description |
|---------|-------------|
| `help` | Display available commands |
| `server <list\|set\|add>` | Manage servers (list, switch, or add new) |
| `index` | Automatically index plugins from server folder |
| `index -s` | Index plugins in silent mode (skip prompts) |
| `check` | Check for updates for all plugins |
| `list` | List all plugins in the index |
| `list <version>` | Filter plugins by Minecraft version (e.g., `list 1.21`) |
| `update` | Download all outdated plugins |
| `download <name>` | Download a specific plugin |
| `download all` | Download all indexed plugins |
| `add <platform> <name>` | Manually add a plugin (spigot/modrinth) |
| `exit` | Quit the application |

## GitHub Support

You can now add plugins from GitHub repositories! During indexing, if a plugin isn't found on Spigot or Modrinth, you'll be prompted to provide a URL. GitHub URLs are fully supported:

**Supported URL formats:**
- `https://github.com/owner/repo`
- `https://github.com/owner/repo/releases`
- `https://github.com/owner/repo.git`

**Version detection:**
- First tries to fetch from GitHub Releases
- Falls back to Git Tags if no releases exist
- Automatically strips `v` prefix from version tags

**Download support:**
- Automatically finds `.jar` files in release assets
- Works with both releases and tags

## UserPlugins.json

For plugins not found automatically, you can pre-configure them in `UserPlugins.json`:

```json
{
  "plugins": [
    {
      "plugin_name": "MyPlugin",
      "plugin_id": "owner/repo",
      "plugin_repository": "https://github.com/owner/repo"
    }
  ]
}
```

## Notes

- GitHub API has a rate limit of 60 requests/hour without authentication
- Version comparison uses semantic versioning
- Downloaded plugins are saved to `plugins/{ServerName}/`

---

## 💖 Support & Sponsorship

If MC-Plugin-Manager helped manage or update your Minecraft server plugins, consider supporting ongoing development:

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/dazzo31)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/dazzo31)
