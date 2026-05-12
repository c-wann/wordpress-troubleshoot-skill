# WordPress-Troubleshoot-Skill

Reusable [GitHub Copilot CLI](https://githubnext.com/projects/copilot-cli) skills for infrastructure troubleshooting.

## Skills

| Skill | Trigger keywords |
|---|---|
| [`wordpress-bugfix`](./wordpress-bugfix/SKILL.md) | `wordpress 502`, `wordpress broken`, `deactivate plugin`, `wordpress redirect loop`, `wp-config fix`, `nginx wordpress`, `wordpress azure app gateway` |
| [`azure-migration`](./azure-migration/SKILL.md) | `migrate resource group`, `move resources`, `cross-subscription`, `move VMs`, `move App Gateway` |

## Install

Add this repo as a marketplace in your `~/.copilot/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "my-skills": {
      "source": {
        "source": "github",
        "repo": "c-wann/copilot-skills"
      }
    }
  },
  "enabledPlugins": {
    "copilot-skills@my-skills": true
  }
}
```

Then run:
```
gh copilot install-skill c-wann/copilot-skills
```

Or place locally — Copilot CLI auto-discovers `SKILL.md` files in subdirectories of your working directory.
