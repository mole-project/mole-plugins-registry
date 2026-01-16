# 🔌 Mole Vault Plugin Registry

Official registry of community-verified plugins for [Mole Vault](https://github.com/mole-project/mole-vault).

## 📦 Available Plugins

| Plugin | Version | Signature | Description |
|--------|---------|-----------|-------------|
| 🥠 fortune-cookie | 1.1.0 | ⭐ Community | Random motivational messages |
| 📦 export-zip | 1.1.0 | ⭐ Community | Export folders as ZIP files |

## 🚀 Installing Plugins

1. Open Mole Vault
2. Go to **Plugins → Explore**
3. Click **Install** on desired plugin

## 🛠 Publishing Your Plugin

1. Create your plugin using `core-dev plugin new`
2. Build and test your plugin
3. Sign with `core-dev plugin sign` (Community signature)
4. Pack with `core-dev plugin pack`
5. Open a PR adding your `.mole` to `packages/` and updating `plugins.json`

### Requirements for Community Signature

- `description` field is **required**
- `homepage` field is optional but recommended
- Plugin must pass validation (clippy, fmt for Rust projects)

## 📁 Repository Structure

```
.
├── plugins.json          # Registry index
├── packages/             # .mole packages
│   ├── fortune-cookie-v1.1.0.mole
│   └── export-zip-v1.1.0.mole
└── README.md
```

## 📜 License

MIT
