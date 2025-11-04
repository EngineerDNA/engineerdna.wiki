

Get from installation to insights in 5 minutes.

---

## Step 1: Install & Initialize

```bash
# Install (see Installation guide for other platforms)
brew install engineerdna

# Initialize (creates ~/.engineerdna/)
engineerdna init

# Start the server
engineerdna serve
```

You should see:
```
🚀 EngineerDNA v1.0.0
📊 Database: ~/.engineerdna/engineerdna.db
🔌 Plugins: 4 available
🌐 Web UI: http://localhost:3847

Press Ctrl+C to stop
```

Keep this terminal open and proceed to Step 2.

---

## Step 2: Open the UI

Open your browser to:
```
http://localhost:3847
```

You'll see the EngineerDNA dashboard (currently empty).

---

## Step 3: Configure GitHub Plugin

1. Click **"Plugins"** in the navigation

2. Find the **GitHub** plugin card and click **"Configure"**

3. You'll need a GitHub Personal Access Token:
   - Go to [github.com/settings/tokens](https://github.com/settings/tokens)
   - Click "Generate new token (classic)"
   - Select scopes: `repo`, `read:org`, `read:user`
   - Copy the token

4. In EngineerDNA, enter:
   - **Token:** Your GitHub token (it will be encrypted locally)
   - **Organization:** Your GitHub org name (e.g., `acme-corp`)

5. Click **"Save"**

6. Click **"Test Connection"** to verify it works

---

## Step 4: Sync Your Data

1. Click **"Sync Now"** on the GitHub plugin

2. Wait while it fetches your PRs and issues (first sync takes 30-60 seconds)

3. You'll see a success message: "Synced 150 events"

4. Click **"Dashboard"** in the navigation

You should now see:
- Total PRs merged
- Total issues closed
- Team size
- Recent activity

---

## Step 5: Generate AI Insights (Optional)

If you want AI-powered analysis:

1. Click **"Plugins"** → Find **"AI Insights"**

2. Click **"Configure"** and enter:
   - **Provider:** `anthropic` (or `openai`)
   - **API Key:** Your Claude/GPT API key
   - **Model:** `claude-sonnet-4-20250514`

3. Click **"Save"**

4. Go to **Dashboard** → Click **"Generate Insights"**

5. Wait 10-20 seconds

6. You'll see AI-generated insights like:
   ```
   ⚠️ PR cycle time increased 40%
   Average time from open to merge increased from 2.1 to 2.9 days.
   
   💡 Recommendation: Review PR backlog. 3 PRs stuck in review for 5+ days.
   ```

**Note:** AI insights require an external API key (your own). Data is anonymized before sending.

---

## Step 6: Export to Google Sheets (Optional)

To share with your team or executives:

1. Click **"Plugins"** → Find **"Google Sheets Export"**

2. Click **"Configure"** and follow OAuth flow

3. Enter your Google Sheets ID (from the URL)

4. Click **"Export Now"**

5. Check your Google Sheet - it now has your metrics!

---

## What You've Done

✅ Installed EngineerDNA  
✅ Configured GitHub integration  
✅ Synced your team's data  
✅ Viewed metrics in the dashboard  
✅ (Optional) Generated AI insights  
✅ (Optional) Exported to Google Sheets  

---

## Next Steps

### Automate Your Workflow

Set up automatic syncing in `~/.engineerdna/config.yaml`:

```yaml
sync:
  interval: 1h
  enabled: true
```

Now EngineerDNA will sync every hour automatically.

### Add More Data Sources

- **CSV Import:** Track custom metrics (oncall hours, incidents, etc.)
- **Jira:** Add issue tracking metrics (coming soon)
- **GitLab:** If you use GitLab instead of GitHub (coming soon)

See [[Configuring Plugins]] for details.

### Use the CLI

```bash
# Sync all plugins
engineerdna sync

# Sync specific plugin
engineerdna sync --plugin github

# Generate insights
engineerdna insights generate --plugin ai-insights

# Export data
engineerdna export --format csv --output metrics.csv

# View help
engineerdna --help
```

See [[CLI Commands]] for full reference.

---

## Common First-Time Issues

**"GitHub plugin shows 'error' status"**
- Check your token has the right scopes (`repo`, `read:org`)
- Verify the org name is correct
- Try "Test Connection" again

**"No events showing up after sync"**
- First sync can take 30-60 seconds for large orgs
- Check the terminal where you ran `engineerdna serve` for error logs
- Try: `engineerdna sync --plugin github` from CLI to see detailed output

**"AI insights not generating"**
- Verify your API key is correct
- Check you have credits/billing set up with Anthropic/OpenAI
- First insight generation takes 10-20 seconds

**"Google Sheets export fails"**
- OAuth setup is tricky - make sure you completed the full flow
- Check the Sheet ID is correct (from the URL)
- Verify you have edit permissions on the sheet

---

## Getting Help

- **Questions:** [GitHub Discussions](https://github.com/yourusername/engineerdna/discussions)
- **Bugs:** [GitHub Issues](https://github.com/yourusername/engineerdna/issues)
- **Need a feature:** [Open a feature request](https://github.com/yourusername/engineerdna/issues/new)

---

## What's Next?

- **[[Configuring Plugins]]** - Set up more data sources
- **[[Anonymization]]** - Protect your team's privacy
- **[[Plugin Development Guide]]** - Build your own plugin
- **[[Contributing Guide]]** - Help make EngineerDNA better