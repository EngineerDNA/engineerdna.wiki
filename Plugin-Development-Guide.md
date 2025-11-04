Write your own EngineerDNA plugins in **any language**. If it can read stdin and write stdout, it can be a plugin.

---

## Quick Example

Here's a complete plugin in 50 lines of Go:

```go
package main

import "github.com/engineerdna/engineerdna/plugins/plugin-sdk"

type HelloPlugin struct {
    message string
}

func (p *HelloPlugin) Info() sdk.PluginInfo {
    return sdk.PluginInfo{
        Name:        "hello",
        Version:     "1.0.0",
        Type:        "source",
        Description: "Example plugin",
    }
}

func (p *HelloPlugin) Configure(config map[string]string) error {
    p.message = config["message"]
    return nil
}

func (p *HelloPlugin) Health() sdk.HealthResult {
    return sdk.HealthResult{Healthy: true, Message: "All good!"}
}

func (p *HelloPlugin) Sync(since time.Time) ([]sdk.Event, error) {
    return []sdk.Event{
        {
            ID:        "hello_1",
            Type:      "greeting",
            Source:    "hello",
            Timestamp: time.Now(),
            Actor:     "world",
            Data:      map[string]interface{}{"message": p.message},
        },
    }, nil
}

func main() {
    sdk.Serve(&HelloPlugin{})
}
```

That's it. This plugin works.

---

## Plugin Types

Choose one type:

### Source Plugin
Brings data **IN** (GitHub, CSV, Jira, etc.)

**Required methods:**
- `Info()` - Metadata
- `Configure()` - Set config
- `Health()` - Test connection
- `Sync(since)` - Fetch events since timestamp

### Destination Plugin
Sends data **OUT** (Google Sheets, Slack, PDF, etc.)

**Required methods:**
- `Info()` - Metadata
- `Configure()` - Set config
- `Health()` - Test connection
- `Export(data)` - Send data somewhere

### Processor Plugin
Transforms data (AI analysis, custom metrics, etc.)

**Required methods:**
- `Info()` - Metadata
- `Configure()` - Set config
- `Health()` - Test connection
- `Analyze(events)` - Process and return insights

---

## Step 1: Choose Your Language

**Go (Recommended):**
- Use our SDK: `github.com/engineerdna/engineerdna/plugins/plugin-sdk`
- 4 methods, call `sdk.Serve()`, done

**Python:**
- Read from `sys.stdin`, write to `sys.stdout`
- Parse JSON-RPC messages manually
- See [Python example](https://github.com/engineerdna/engineerdna-plugins/tree/main/examples/python)

**JavaScript/TypeScript:**
- Same as Python
- See [Node.js example](https://github.com/engineerdna/engineerdna-plugins/tree/main/examples/nodejs)

**Rust, Ruby, anything:**
- Implement JSON-RPC protocol over stdin/stdout
- See [[Plugin Protocol]] for wire format

---

## Step 2: Create Plugin Structure

```bash
mkdir -p ~/.engineerdna/plugins/myplugin
cd ~/.engineerdna/plugins/myplugin
```

Create two files:

**1. `plugin.json`** (metadata)
```json
{
  "name": "myplugin",
  "version": "1.0.0",
  "type": "source",
  "description": "My awesome plugin",
  "author": "Your Name",
  "config_fields": [
    {
      "name": "api_key",
      "type": "password",
      "required": true,
      "description": "Your API key",
      "secret": true
    }
  ]
}
```

**2. `main.go`** (or `main.py`, `index.js`, etc.)

See examples below for your language.

---

## Step 3: Implement the Protocol

### Using Go SDK (Easy Mode)

```go
package main

import (
    "time"
    sdk "github.com/engineerdna/engineerdna/plugins/plugin-sdk"
)

type MyPlugin struct {
    apiKey string
}

func (p *MyPlugin) Info() sdk.PluginInfo {
    return sdk.PluginInfo{
        Name:        "myplugin",
        Version:     "1.0.0",
        Type:        "source",
        Description: "My awesome plugin",
        ConfigFields: []sdk.ConfigField{
            {
                Name:        "api_key",
                Type:        "password",
                Required:    true,
                Description: "Your API key",
                Secret:      true,
            },
        },
    }
}

func (p *MyPlugin) Configure(config map[string]string) error {
    p.apiKey = config["api_key"]
    if p.apiKey == "" {
        return fmt.Errorf("api_key is required")
    }
    return nil
}

func (p *MyPlugin) Health() sdk.HealthResult {
    // Test your API connection here
    // Return Healthy: true if working
    return sdk.HealthResult{
        Healthy: true,
        Message: "Connected successfully",
    }
}

func (p *MyPlugin) Sync(since time.Time) ([]sdk.Event, error) {
    // Call your API, fetch data since 'since' timestamp
    // Convert to sdk.Event format
    
    events := []sdk.Event{
        {
            ID:        "unique_id_1",
            Type:      "my_event_type",
            Source:    "myplugin",
            SourceID:  "external_id_123",
            Timestamp: time.Now(),
            Actor:     "alice",
            Data: map[string]interface{}{
                "field1": "value1",
                "field2": 42,
            },
        },
    }
    
    return events, nil
}

func main() {
    sdk.Serve(&MyPlugin{})
}
```

### Without SDK (Python Example)

```python
#!/usr/bin/env python3
import sys
import json
import time

def handle_request(request):
    method = request["method"]
    params = request.get("params", {})
    
    if method == "plugin.info":
        return {
            "name": "myplugin",
            "version": "1.0.0",
            "type": "source",
            "description": "My plugin"
        }
    
    elif method == "plugin.configure":
        # Store config somewhere (global var, file, etc.)
        return {"status": "ok"}
    
    elif method == "plugin.health":
        return {"healthy": True, "message": "OK"}
    
    elif method == "source.sync":
        since = params.get("since")
        # Fetch your data here
        events = [
            {
                "id": "event_1",
                "type": "my_event",
                "source": "myplugin",
                "timestamp": time.time(),
                "actor": "alice",
                "data": {"key": "value"}
            }
        ]
        return {"events": events}
    
    else:
        raise ValueError(f"Unknown method: {method}")

def main():
    for line in sys.stdin:
        request = json.loads(line)
        try:
            result = handle_request(request)
            response = {"result": result, "id": request["id"]}
        except Exception as e:
            response = {
                "error": {"code": 2000, "message": str(e)},
                "id": request["id"]
            }
        
        print(json.dumps(response), flush=True)

if __name__ == "__main__":
    main()
```

---

## Step 4: Build & Install

### Go Plugin

```bash
# Build
go build -o myplugin main.go

# Make executable
chmod +x myplugin

# EngineerDNA will find it automatically in ~/.engineerdna/plugins/myplugin/
```

### Python Plugin

```bash
# Make executable
chmod +x main.py

# Add shebang to top of file
#!/usr/bin/env python3

# Rename to match plugin name
mv main.py myplugin
```

---

## Step 5: Test Your Plugin

### From UI

1. Restart EngineerDNA: `engineerdna serve`
2. Go to `http://localhost:3847/plugins`
3. Your plugin should appear
4. Click "Configure" and test

### From CLI

```bash
# Test health
engineerdna plugins test myplugin

# Configure
engineerdna plugins configure myplugin --api-key "test123"

# Sync
engineerdna sync --plugin myplugin

# View events
engineerdna events list --source myplugin
```

### Manual Testing

```bash
# Send JSON-RPC directly to your plugin
echo '{"method":"plugin.info","params":{},"id":"1"}' | ./myplugin
```

Should return plugin metadata.

---

## Event Schema

All events must have this structure:

```go
type Event struct {
    ID        string                 // Unique ID
    Type      string                 // Event type (e.g., "pull_request", "issue")
    Source    string                 // Your plugin name
    SourceID  string                 // ID from external system
    Timestamp time.Time              // When it happened
    Actor     string                 // Who did it (username, email, etc.)
    Data      map[string]interface{} // Your custom data
}
```

**Example for a GitHub PR:**
```json
{
  "id": "github_pr_123",
  "type": "pull_request",
  "source": "github",
  "source_id": "acme/backend#123",
  "timestamp": "2024-01-15T10:30:00Z",
  "actor": "alice",
  "data": {
    "action": "merged",
    "title": "Add authentication",
    "additions": 150,
    "deletions": 20
  }
}
```

---

## Best Practices

### 1. Handle Errors Gracefully

```go
func (p *MyPlugin) Sync(since time.Time) ([]sdk.Event, error) {
    data, err := p.fetchFromAPI()
    if err != nil {
        return nil, fmt.Errorf("API error: %w", err)
    }
    // ...
}
```

Return error codes:
- `1000` - Configuration error
- `1001` - Authentication failed
- `1002` - Rate limit exceeded
- `1003` - Network error

### 2. Support Incremental Sync

Only fetch data since the `since` timestamp:

```go
func (p *MyPlugin) Sync(since time.Time) ([]sdk.Event, error) {
    // Good: Only fetch new data
    events := p.fetchEventsSince(since)
    
    // Bad: Fetch everything every time
    events := p.fetchAllEvents()
}
```

### 3. Respect Rate Limits

```go
if resp.StatusCode == 429 {
    retryAfter := resp.Header.Get("Retry-After")
    time.Sleep(time.Duration(retryAfter) * time.Second)
    // Retry
}
```

### 4. Use Source IDs for Deduplication

```go
event := sdk.Event{
    ID:       "github_pr_123",     // Our internal ID
    SourceID: "acme/backend#123",  // External ID (for dedup)
    // ...
}
```

EngineerDNA uses `source + source_id` to deduplicate events.

### 5. Log to stderr, Not stdout

```go
// Good
fmt.Fprintf(os.Stderr, "Fetching data from API...\n")

// Bad (breaks JSON-RPC protocol)
fmt.Println("Fetching data from API...")
```

Stdout is reserved for JSON-RPC messages.

---

## Publishing Your Plugin

1. **Create a GitHub repo:** `engineerdna-plugin-myplugin`

2. **Add README with:**
   - What it does
   - How to install
   - Configuration options
   - Example usage

3. **Add to plugin registry:**
   - Open PR to [engineerdna-plugins](https://github.com/engineerdna/engineerdna-plugins)
   - We'll add it to the marketplace

4. **Tag a release:**
   ```bash
   git tag v1.0.0
   git push --tags
   ```

---

## Examples to Learn From

**Official Plugins:**
- [GitHub](https://github.com/engineerdna/engineerdna/tree/main/plugins/github) - Source plugin in Go
- [CSV Import](https://github.com/engineerdna/engineerdna/tree/main/plugins/csv-import) - Source plugin in Go
- [AI Insights](https://github.com/engineerdna/engineerdna/tree/main/plugins/ai-insights) - Processor plugin in Go
- [Google Sheets](https://github.com/engineerdna/engineerdna/tree/main/plugins/google-sheets-export) - Destination plugin in Go

**Community Plugins:**
- Coming Soon

---

## Getting Help

- **Questions?** [GitHub Discussions](https://github.com/engineerdna/engineerdna/discussions)
- **Plugin not working?** [Open an issue](https://github.com/engineerdna/engineerdna/issues)
- **Need SDK help?** Check [[Plugin SDK Reference]]

---

## Next Steps

- **[[Plugin SDK Reference]]** - Complete API documentation
- **[[Plugin Protocol]]** - Low-level wire format
- **[[Example Plugins]]** - More examples in different languages
- **[[Contributing Guide]]** - Submit your plugin to the marketplace