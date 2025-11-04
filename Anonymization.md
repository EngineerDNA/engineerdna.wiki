Protect your team's identity when sending data to external APIs (AI, exports, etc.).

---

## Why Anonymization?

**The Problem:**
You want AI insights, but you don't want to send "Alice Johnson worked on PR #123" to Claude/GPT.

**The Solution:**
EngineerDNA automatically converts real names to anonymous IDs before sending data externally:
- Real: "Alice Johnson merged PR #123"
- Anonymized: "Engineer_A merged PR #123"

When results come back, EngineerDNA converts back to real names for local storage and display.

**Your team's identity stays private. You still get insights.**

---

## How It Works

### 1. Bidirectional Mapping

EngineerDNA maintains an encrypted mapping table:

```
Real Name        → Anonymized ID
Alice Johnson    → Engineer_A
Bob Smith        → Engineer_B
Carol White      → Engineer_C
```

### 2. Automatic Anonymization

When you use plugins that send data externally (AI Insights, etc.), EngineerDNA:
1. Automatically anonymizes names before sending
2. Logs what was sent (audit trail)
3. Deanonymizes results when they come back

### 3. You Control It

You choose:
- Which plugins require anonymization
- Which anonymization strategy to use
- What gets anonymized (names, repos, commits)

---

## Anonymization Strategies

Choose how to anonymize:

### Sequential (Default)
```
Alice Johnson → Engineer_A
Bob Smith     → Engineer_B
Carol White   → Engineer_C
```

**Pros:**
- Human-readable
- Easy to reference ("Engineer_A had high activity")

**Cons:**
- Order reveals something (A joined before B)
- Deterministic (same input = same output)

**Best for:** AI insights, internal reports

---

### Hash
```
Alice Johnson → eng_a1b2c3d4
Bob Smith     → eng_e5f6g7h8
Carol White   → eng_i9j0k1l2
```

**Pros:**
- Deterministic (same input = same output always)
- No ordering information leaked
- Still somewhat readable

**Cons:**
- Hash collision possible (very rare)
- Can be reversed if someone has the mapping

**Best for:** Exports to Google Sheets, Slack

---

### UUID
```
Alice Johnson → 550e8400-e29b-41d4-a716-446655440000
Bob Smith     → 6ba7b810-9dad-11d1-80b4-00c04fd430c8
Carol White   → 7c9e6679-7425-40de-944b-e07fc1f90ae7
```

**Pros:**
- Maximum privacy
- Truly random (no pattern)
- Impossible to guess or infer

**Cons:**
- Not human-readable
- Hard to reference ("Engineer 550e8400...")
- Non-deterministic (same input might get different UUIDs)

**Best for:** Sharing anonymized data with third parties permanently

---

## Configuring Anonymization

### For Specific Plugins

1. Go to **Plugins** → Find **AI Insights**

2. Click **"Anonymization Settings"**

3. Toggle **"Enable Anonymization"** (some plugins require it)

4. Choose **Strategy:** Sequential, Hash, or UUID

5. Select **Fields to Anonymize:**
   - ✓ Actor (who did it)
   - ✓ Author (PR/issue author)
   - ✓ Assignee (who it's assigned to)
   - ✓ Reviewers (who reviewed)

6. Click **"Save"**

### Global Settings

To enforce anonymization for ALL external plugins:

Edit `~/.engineerdna/config.yaml`:

```yaml
anonymization:
  global_policy: enforce  # or 'optional', 'disabled'
  default_strategy: sequential
  exceptions:
    - plugin: github  # Source plugins don't need anonymization
```

---

## What Gets Anonymized

### Always Anonymized (for external APIs)
- **Names:** Alice Johnson → Engineer_A
- **Emails:** alice@company.com → Engineer_A@anonymous
- **Usernames:** @alice → @Engineer_A

### Optional Anonymization
- **Repository names:** acme-backend → Project_X
- **Commit messages:** Strip names/emails from messages
- **Timestamps:** Round to nearest hour (prevent timezone inference)

### Never Anonymized
- **Metrics:** PR count, cycle time, issue count (these are numbers, not PII)
- **Metadata:** Labels, tags, status (no identity info)

---

## Viewing the Mapping

### In UI

1. Go to **Settings** → **Anonymization**

2. Click **"View Mapping Table"**

3. You'll see:
   ```
   Real Name        Anonymized ID    Used By
   Alice Johnson    Engineer_A       ai-insights, slack-digest
   Bob Smith        Engineer_B       ai-insights
   Carol White      Engineer_C       -
   ```

### Via CLI

```bash
engineerdna anonymize list
```

---

## Audit Trail

Every external data transmission is logged:

```
Timestamp             Plugin         Events    Anonymized    Destination
2024-01-15 10:30:00  ai-insights    150       Yes           Claude API
2024-01-15 10:35:00  google-sheets  45        No            Google Sheets
2024-01-15 11:00:00  slack-digest   25        Yes           Slack
```

View audit log:
- **UI:** Settings → Audit Log
- **CLI:** `engineerdna audit log`

---

## Resetting the Mapping

If you want to regenerate all anonymous IDs:

```bash
engineerdna anonymize reset
```

**Warning:** This creates new IDs for everyone. Any external systems still using old IDs won't match.

---

## Example: AI Insights Flow

### Before Anonymization
```json
{
  "events": [
    {
      "type": "pull_request",
      "actor": "Alice Johnson",
      "data": {
        "title": "Add authentication",
        "author": "Alice Johnson",
        "repo": "acme-corp/backend"
      }
    }
  ]
}
```

### After Anonymization (sent to Claude API)
```json
{
  "events": [
    {
      "type": "pull_request",
      "actor": "Engineer_A",
      "data": {
        "title": "Add authentication",
        "author": "Engineer_A",
        "repo": "Project_X"
      }
    }
  ]
}
```

### AI Response (anonymized)
```json
{
  "insights": [
    {
      "title": "High activity from Engineer_A",
      "description": "Engineer_A merged 12 PRs this week, 3x team average"
    }
  ]
}
```

### After Deanonymization (stored locally)
```json
{
  "insights": [
    {
      "title": "High activity from Alice Johnson",
      "description": "Alice Johnson merged 12 PRs this week, 3x team average"
    }
  ]
}
```

**You see real names. Claude never did.**

---

## Security Details

### Encryption
The mapping table itself is encrypted:
- **Algorithm:** AES-256-GCM
- **Key location:** OS keychain (macOS Keychain, Linux Secret Service, Windows DPAPI)
- **Fallback:** `ENGINEERDNA_MASTER_KEY` environment variable

### Storage
```
~/.engineerdna/
├── engineerdna.db          # Events (may contain real names)
├── anonymization_map.db    # Encrypted mapping table
└── config.yaml             # Policies (not sensitive)
```

### Process Isolation
Plugins run as separate processes and cannot access:
- Other plugins' configs
- The anonymization mapping table
- Encrypted API keys from other plugins

---

## Best Practices

### ✅ Do This

**Use anonymization for:**
- AI analysis (Claude, GPT)
- Public Slack channels
- Shared Google Sheets
- External exports

**Use sequential strategy for:**
- Internal tools
- AI insights (human-readable)

**Use UUID strategy for:**
- Permanent external sharing
- Compliance requirements
- Maximum privacy

### ❌ Don't Do This

**Don't disable anonymization for:**
- AI plugins (required by default)
- Public exports
- External APIs

**Don't use sequential if:**
- You're sharing data outside your company
- Compliance requires maximum anonymization

---

## FAQ

**Q: Can someone de-anonymize the data?**  
A: Only if they have access to your local EngineerDNA database. External APIs (Claude, Google Sheets) never get the mapping table.

**Q: What if I export to my personal Google Sheet?**  
A: You can disable anonymization for that export. It's your sheet, your data.

**Q: Does anonymization work for custom CSV metrics?**  
A: Yes. If your CSV has names, they'll be anonymized before sending to external plugins.

**Q: Can I manually set anonymous IDs?**  
A: Not currently. Use hash strategy if you need deterministic IDs.

**Q: What happens if two people have the same name?**  
A: EngineerDNA uses email as the unique key, so "Alice Johnson" and "Alice Johnson" with different emails get different IDs.

---

## Troubleshooting

**"AI insights showing anonymous IDs, not real names"**
- This is a bug. Insights should be deanonymized before display.
- Report it: [GitHub Issues](https://github.com/engineerdna/engineerdna/issues)

**"Want to see what data was sent to Claude"**
- Check the audit log: Settings → Audit Log
- Or: `engineerdna audit log --plugin ai-insights`

**"Accidentally reset mapping, now old exports don't match"**
- Mapping is in `~/.engineerdna/anonymization_map.db`
- If you backed it up before reset, restore it
- Otherwise, you'll need to regenerate old exports

---

## Next Steps

- **[[Configuring Plugins]]** - Set up plugins with anonymization
- **[[Generating Insights]]** - Use AI with privacy
- **[[CLI Commands]]** - Manage anonymization via CLI