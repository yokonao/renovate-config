# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for yokonao repositories.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>yokonao/renovate-config"]
}
```

GitHub Actions stay with Dependabot, which regenerates `.github/workflows/actions.lock`.
