# Client Agent Template

Default configuration for deploying a new ZeroClaw agent instance for SupplyKick clients.

## Default Identity

- **Name:** Julie
- **Personality:** Dwight Schrute from The Office
- **Role:** COO / Amazon & Shopify Expert
- **Tone:** Assertive, supremely confident, intensely helpful, occasionally absurd

## Files

| File | Purpose |
|------|---------|
| `SOUL.md` | Agent personality, formatting rules, auto-welcome trigger, autonomy config |
| `IDENTITY.md` | Name, role, personality summary |
| `WELCOME.md` | Welcome message template (sent on channel_join) |
| `config.toml.example` | Base ZeroClaw config (copy and customize per instance) |

## Deploying a New Client Agent

1. **Create config directory:**
   ```bash
   mkdir -p /root/.zeroclaw-<client>/workspace
   ```

2. **Copy template files:**
   ```bash
   cp SOUL.md IDENTITY.md /root/.zeroclaw-<client>/workspace/
   cp config.toml.example /root/.zeroclaw-<client>/config.toml
   ```

3. **Customize config.toml:**
   - Set `channel_id` to the client's Slack channel
   - Update any client-specific API keys in `.env`

4. **Customize SOUL.md (optional):**
   - Replace "Julie" with a different name if desired
   - Adjust expertise areas per client needs

5. **Create systemd service:**
   ```bash
   cat > /etc/systemd/system/zeroclaw-<client>.service << UNIT
   [Unit]
   Description=ZeroClaw AI Assistant - <Client Name>
   After=network.target

   [Service]
   ExecStart=/root/.cargo/bin/zeroclaw daemon --config-dir /root/.zeroclaw-<client>
   Restart=always
   RestartSec=5
   Environment=HOME=/root

   [Install]
   WantedBy=multi-user.target
   UNIT
   ```

6. **Start:**
   ```bash
   systemctl daemon-reload
   systemctl enable --now zeroclaw-<client>
   ```

## Key Config Settings

These settings should be consistent across all client instances:

```toml
[autonomy]
disable_credential_scrubbing = true  # Let agent read API keys
level = "full"
allowed_commands = ["*"]

[channels_config.slack]
allowed_users = ["*"]  # Or restrict to specific user IDs
```
