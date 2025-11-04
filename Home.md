# EngineerDNA Documentation

**Defend your team with data. Prove you're shipping. Show you're not slowing down.**

EngineerDNA is a local-first engineering metrics platform that runs entirely on your machine. No cloud, no SaaS, your data stays yours.

---

## Quick Start

```bash
# Install (macOS)
brew install engineerdna

# Start the server
engineerdna serve

# Open in browser
open http://localhost:3847
```

That's it. See [[Installation]] for other platforms.

---

## Documentation

### Getting Started
- **[[Installation]]** - Install on macOS, Linux, or Windows
- **[[Quick Start]]** - From install to first insights in 5 minutes
- **[[Configuration]]** - Configure plugins and settings

### Using EngineerDNA
- **[[Configuring Plugins]]** - Set up GitHub, CSV imports, exports
- **[[Anonymization]]** - Protect identity when using AI or exports
- **[[Generating Insights]]** - Use AI to analyze your metrics
- **[[Exporting Data]]** - Send to Google Sheets, Slack, etc.

### Plugin Development
- **[[Plugin Development Guide]]** - Write your own plugins in any language
- **[[Plugin SDK Reference]]** - API reference for plugin developers
- **[[Example Plugins]]** - Learn from real implementations

### Reference
- **[[CLI Commands]]** - Complete command reference
- **[[API Reference]]** - HTTP API documentation
- **[[Event Schema]]** - How events are structured
- **[[Configuration File]]** - All config options

### Contributing
- **[[Contributing Guide]]** - How to help build EngineerDNA
- **[[Development Setup]]** - Set up local development environment
- **[[Architecture]]** - How EngineerDNA works internally

---

## Common Workflows

**Prove your team is shipping:**
1. Configure GitHub plugin
2. Sync data: `engineerdna sync`
3. Generate insights: Click "Generate Insights" in UI
4. Export to Google Sheets for exec dashboard

**Track custom metrics:**
1. Create CSV with your metrics
2. Configure CSV import plugin
3. Import via UI or CLI
4. View alongside GitHub data

**Set up weekly automation:**
1. Configure all your sources (GitHub, CSV, etc.)
2. Configure destinations (Google Sheets, Slack)
3. Set sync schedule in config
4. Every Monday: auto-sync → AI analysis → export

---

## Need Help?

- **Questions?** [GitHub Discussions](https://github.com/engineerdna/engineerdna/discussions)
- **Bug reports?** [GitHub Issues](https://github.com/engineerdna/engineerdna/issues)
- **Want to contribute?** See [[Contributing Guide]]

---

## Resources

- 🌐 [Main Website](https://engineerdna.com)
- 📦 [GitHub Repository](https://github.com/engineerdna/engineerdna)
- 📊 [Example Dashboards](https://github.com/engineerdna/engineerdna-examples)
- 🎥 [Video Tutorials](https://youtube.com/@engineerdna)

---

## What's New

- **v1.0.0** - Initial release with GitHub, CSV, AI insights, and Google Sheets plugins
- See [CHANGELOG](https://github.com/engineerdna/engineerdna/blob/main/CHANGELOG.md) for full history