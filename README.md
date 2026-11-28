# Bot Management CLI

A lightweight, systemd-based CLI for managing bots and background services on Linux. Provides process management, resource monitoring, automatic restarts, startup on boot, and logging without requiring an additional process manager or daemon.

## Setup

1. Enable user services to run without an active login session:

   ```bash
   sudo loginctl enable-linger "$USER"
   ```

2. Make the CLI executable and add it to your PATH:

   ```bash
   chmod +x scripts/bot
   mkdir -p ~/.local/bin
   ln -s "$(realpath scripts/bot)" ~/.local/bin/bot
   ```

   Make sure `~/.local/bin` is included in your PATH.

3. Copy the example service file:

   ```bash
   cp services/bot.service services/mybot.service
   ```

4. Edit `services/mybot.service` and configure `Description`, `WorkingDirectory`, and `ExecStart` according to your application.

5. Register and start the service:

   ```bash
   bot register mybot
   bot start mybot
   ```

## Commands

| Command | Description |
| --- | --- |
| `bot list` | List services, status, uptime, CPU and memory usage |
| `bot start <name>` | Start a service |
| `bot stop <name>` | Stop a service |
| `bot restart <name>` | Restart a service |
| `bot status <name>` | Show detailed service status |
| `bot log <name>` | Follow service logs |
| `bot register <name>` | Validate, register and enable a service |
| `bot unregister <name>` | Stop and unregister a service |
| `bot enable <name>` | Enable startup on boot |
| `bot disable <name>` | Disable startup on boot |
| `bot verify <name>` | Validate service configuration |
| `bot reload` | Reload systemd configuration |
| `bot apply <name>` | Validate, reload and restart running services |
| `bot monit` | Monitor system-wide resource usage |
| `bot help` | Show available commands |

Use `all` in place of a service name to target all services. Running `bot` without arguments defaults to `bot list`.

## Usage

Services are automatically discovered from the `services/` directory. No manual registration in the CLI itself is required.

After updating application code:

```bash
bot restart mybot
```

After modifying a service configuration:

```bash
bot apply mybot
```

To monitor all services continuously:

```bash
watch -c -n 2 bot list
```

To remove a service:

```bash
bot unregister mybot
rm services/mybot.service
```

Registered and enabled services automatically start on boot when user lingering is enabled.

The CLI uses native systemd and journald functionality and is runtime-independent, supporting Node.js, Bun, Python, and other executables.
