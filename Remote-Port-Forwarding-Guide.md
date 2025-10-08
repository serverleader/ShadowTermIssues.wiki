# Remote Port Forwarding Guide

This guide explains how to set up and use remote port forwarding (reverse tunneling) in ShadowTerm.

## Table of Contents
- [What is Remote Port Forwarding?](#what-is-remote-port-forwarding)
- [Use Cases](#use-cases)
- [Requirements](#requirements)
- [Setup Guide](#setup-guide)
- [Configuration Examples](#configuration-examples)
- [Troubleshooting](#troubleshooting)
- [Technical Details](#technical-details)

## What is Remote Port Forwarding?

Remote port forwarding (also known as reverse tunneling or `-R` forwarding) allows you to expose a local service through a remote SSH server. This is the opposite of local port forwarding.

**Remote Port Forward (Listen Remote):**
```
Internet → Remote Server:port → SSH Tunnel → Your Device:target_port
```

The remote SSH server listens on a specified port and forwards incoming connections back through the SSH tunnel to your local device.

**Comparison with Local Port Forward:**

| Type | Direction | Use Case |
|------|-----------|----------|
| **Local** (Listen Local) | Remote → Local | Access remote services as if they were local |
| **Remote** (Listen Remote) | Local → Remote | Expose local services through remote server |

## Use Cases

Remote port forwarding is useful for:

1. **Exposing Local Services**: Share a local web server, API, or application with others
2. **Bypass Firewalls**: Access devices behind NAT/firewalls from the internet
3. **Development**: Test webhooks from external services (GitHub, Stripe, etc.)
4. **Remote Access**: Provide temporary access to local services without opening firewall ports
5. **SSH Tunneling**: Create a reverse SSH tunnel to access your device from anywhere

## Requirements

### SSH Server Configuration

The remote SSH server must have the following configuration enabled:

1. **Edit SSH Server Config** (usually `/etc/ssh/sshd_config`):

```bash
# Allow TCP forwarding
AllowTcpForwarding yes

# Allow remote port forwarding
GatewayPorts clientspecified
# or
GatewayPorts yes
```

**GatewayPorts Options:**
- `no` (default): Only localhost connections accepted on remote server
- `yes`: Remote server listens on all interfaces (0.0.0.0)
- `clientspecified`: Client can specify the bind address (recommended)

2. **Restart SSH Service**:

```bash
# Linux
sudo systemctl restart sshd

# macOS
sudo launchctl stop com.openssh.sshd
sudo launchctl start com.openssh.sshd
```

### Authentication

You need either:
- SSH key-based authentication (Identity in ShadowTerm)
- Username/password authentication (inline credentials)

### Network Requirements

- SSH access to the remote server
- The remote server must be reachable from the internet (if exposing publicly)
- Your local target service must be running

## Setup Guide

### Step 1: Configure Your Machine

1. Open **ShadowTerm**
2. Go to **Machines**
3. Select or create a machine profile for your remote SSH server
4. Ensure authentication is configured:
   - **Option A**: Associate an Identity (SSH key)
   - **Option B**: Set inline username and password

### Step 2: Create Remote Port Forward

1. Go to **Port Forwards** tab
2. Tap **"+"** to create a new port forward
3. Fill in the configuration:

   - **Name**: Descriptive name (e.g., "Expose Local Web Server")
   - **Machine**: Select your remote SSH server
   - **Forward Type**: Choose **"Remote Port Forward"** (Listen Remote)
   - **Bind Address**: Address on remote server (see below)
   - **Bind Port**: Port on remote server to listen on
   - **Target Address**: Your local service address (usually `localhost` or `192.168.x.x`)
   - **Target Port**: Port of your local service

4. Tap **"Save"**

### Step 3: Start the Port Forward

1. Find your port forward in the list
2. Tap to start it
3. Check logs for confirmation:
   ```
   ✅ [RemotePortForward] Remote port forward established!
   ✅ [RemotePortForward] Server is now listening
   ```

### Step 4: Test the Connection

From another device, connect to:
```
remote_server_address:bind_port
```

The connection will be forwarded through SSH to your local service.

## Configuration Examples

### Example 1: Expose Local Web Server

**Scenario**: Share your local development server (http://localhost:3000) through a remote server

**Configuration**:
- **Name**: "Dev Web Server"
- **Machine**: your-vps.com
- **Forward Type**: Remote Port Forward
- **Bind Address**: `0.0.0.0` (listen on all interfaces)
- **Bind Port**: `8080`
- **Target Address**: `localhost`
- **Target Port**: `3000`

**Result**: http://your-vps.com:8080 → http://localhost:3000

### Example 2: Test Webhooks Locally

**Scenario**: Test GitHub webhooks with your local API

**Configuration**:
- **Name**: "GitHub Webhook Test"
- **Machine**: vps.example.com
- **Forward Type**: Remote Port Forward
- **Bind Address**: `0.0.0.0`
- **Bind Port**: `9000`
- **Target Address**: `localhost`
- **Target Port**: `4000`

**Result**: Configure GitHub webhook to http://vps.example.com:9000/webhook

### Example 3: Reverse SSH Access

**Scenario**: Access your iPad/iPhone from anywhere via SSH

**Configuration**:
- **Name**: "Reverse SSH"
- **Machine**: your-server.com
- **Forward Type**: Remote Port Forward
- **Bind Address**: `localhost` (secure - only server can connect)
- **Bind Port**: `2222`
- **Target Address**: `localhost`
- **Target Port**: `22`

**Result**: From server, run `ssh -p 2222 localhost` to reach your device

### Example 4: Expose Service on Specific Interface

**Scenario**: Only allow connections from remote server's LAN

**Configuration**:
- **Name**: "LAN Only Service"
- **Machine**: gateway-server
- **Forward Type**: Remote Port Forward
- **Bind Address**: `192.168.1.10` (server's LAN IP)
- **Bind Port**: `5000`
- **Target Address**: `localhost`
- **Target Port**: `5000`

**Result**: Only devices on remote server's LAN can connect

## Troubleshooting

### Issue: "remote port forwarding failed for listen port"

**Symptoms**:
```
Warning: remote port forwarding failed for listen port 8080
```

**Causes & Solutions**:

1. **Port Already in Use**:
   ```bash
   # Check on remote server
   netstat -tuln | grep :8080
   # or
   lsof -i :8080
   ```
   Solution: Choose a different port

2. **SSH Server Configuration**:
   ```bash
   # Check remote server config
   grep -E "(AllowTcpForwarding|GatewayPorts)" /etc/ssh/sshd_config
   ```
   Solution: Enable as shown in [Requirements](#requirements)

3. **Permission Denied (ports < 1024)**:
   Solution: Use port ≥ 1024 or run SSH server as root (not recommended)

4. **Firewall Blocking**:
   ```bash
   # Check firewall (Linux)
   sudo iptables -L -n | grep 8080
   sudo ufw status
   ```
   Solution: Allow port in firewall

### Issue: Connection established but no incoming connections

**Symptoms**:
- Port forward shows as active
- Remote server shows port listening (`netstat` confirms)
- But connections from external clients never arrive

**Diagnostic Steps**:

1. **Test from Remote Server First**:
   ```bash
   # SSH into the remote server
   ssh user@remote-server

   # Test locally on server
   curl http://localhost:8080
   ```
   If this works, the tunnel is functional.

2. **Check GatewayPorts Setting**:
   ```bash
   grep GatewayPorts /etc/ssh/sshd_config
   ```
   - `GatewayPorts no`: Only localhost works
   - `GatewayPorts yes` or `clientspecified`: External connections allowed

3. **Verify Bind Address**:
   ```bash
   netstat -tuln | grep :8080
   ```
   Should show:
   - `0.0.0.0:8080` → Listening on all interfaces ✅
   - `127.0.0.1:8080` → Only localhost ❌

4. **Test with Standard OpenSSH** (for comparison):
   ```bash
   ssh -R 0.0.0.0:8080:localhost:3000 user@remote-server
   ```
   If this works but ShadowTerm doesn't, file a bug report.

### Issue: "failed: no identity" or "failed: no authentication configured"

**Symptoms**:
```
failed: no identity
```

**Causes & Solutions**:

1. **Machine Has No Authentication Configured**:
   - Check machine profile has either an associated Identity or inline username/password
   - Edit machine and configure authentication

2. **Identity Missing or Invalid**:
   - Verify the SSH key exists in Identities section
   - Test SSH key works: `ssh -i ~/.ssh/key user@host`

3. **Password Authentication Disabled on Server**:
   - Check server: `grep PasswordAuthentication /etc/ssh/sshd_config`
   - Use SSH key authentication instead

### Issue: Connection drops or times out

**Symptoms**:
- Port forward starts successfully
- Connections work initially but drop after a period
- Or connections hang/timeout

**Solutions**:

1. **Enable Keep-Alive** (on remote server):
   ```bash
   # Add to /etc/ssh/sshd_config
   ClientAliveInterval 60
   ClientAliveCountMax 3
   ```

2. **Client Keep-Alive** (if using OpenSSH client):
   ```bash
   # Add to ~/.ssh/config
   ServerAliveInterval 60
   ServerAliveCountMax 3
   ```

3. **Check Network Stability**:
   - Ensure stable WiFi/cellular connection
   - Test with `ping remote-server`

4. **Background Mode** (iOS/iPadOS):
   - Enable background location updates in ShadowTerm settings (if available)
   - Note: iOS may suspend app, breaking SSH connection

### Issue: "Target connection refused"

**Symptoms**:
- Remote port forward establishes
- Incoming connections fail with "connection refused"

**Causes & Solutions**:

1. **Local Service Not Running**:
   ```bash
   # Check if service is running
   netstat -tuln | grep :3000
   lsof -i :3000
   ```
   Solution: Start your local service

2. **Wrong Target Address**:
   - If targeting another device on LAN, use actual IP (e.g., `192.168.1.100`)
   - If targeting same device, use `localhost` or `127.0.0.1`

3. **Target Service Listening on Wrong Interface**:
   - Service may be bound to `127.0.0.1` only
   - Solution: Configure service to listen on `0.0.0.0` or specific IP

4. **Firewall on Local Device**:
   - Check local firewall allows connections to target port

### Issue: Can't see any logs / debugging

**Solution**:

1. Go to **Settings** → **Diagnostic Logs**
2. Enable **"Port Forward"** filter
3. Look for messages tagged with:
   - `[RemotePortForward]`
   - `[PortForward]`
   - `[Citadel]`

### Issue: Port forward works via SSH command line but not in ShadowTerm

**Known Issue**: There is a known limitation in the Citadel SSH library where incoming forwarded-tcpip connections may not be properly received, even though the SSH protocol handshake succeeds.

**Workaround**: Use OpenSSH command line for now:
```bash
ssh -R 0.0.0.0:8080:localhost:3000 user@remote-server
```

**Status**: This is being investigated. The issue appears to be in Citadel's handling of server-initiated SSH channels.

## Technical Details

### Architecture

Remote port forwarding uses the SSH protocol's `tcpip-forward` global request and `forwarded-tcpip` channel type.

**Flow**:
1. Client sends `tcpip-forward` global request to server
2. Server binds to specified address:port
3. When connection arrives, server opens `forwarded-tcpip` channel to client
4. Client receives channel and connects to local target
5. Data flows bidirectionally: Remote ← SSH Tunnel → Local

### Implementation

ShadowTerm uses:
- **Citadel**: High-level SSH client library
- **SwiftNIO SSH**: Low-level SSH protocol implementation
- **SwiftNIO**: Event-driven networking framework

### Security Considerations

1. **Authentication**: Always use SSH key authentication when possible
2. **Bind Address**: Use `localhost` for secure, server-only access
3. **Firewall**: Don't expose sensitive services to 0.0.0.0 without proper security
4. **Monitoring**: Check logs regularly for unauthorized access attempts
5. **Temporary Access**: Stop port forwards when not needed
6. **SSH Server Hardening**: Follow SSH security best practices on remote server

### Performance

- **Bandwidth**: Limited by SSH connection speed
- **Latency**: Added SSH tunnel latency (typically 20-100ms)
- **Concurrent Connections**: Multiple concurrent connections supported
- **Keep-Alive**: Uses TCP keep-alive to maintain long-running connections

### Limitations

1. **iOS Background Mode**: iOS may suspend app, breaking SSH connection
2. **Network Changes**: Connection may drop on network change (WiFi ↔ Cellular)
3. **Server Restrictions**: Remote server must allow TCP forwarding
4. **Port Restrictions**: Ports < 1024 require root on server
5. **Known Bug**: Citadel library may not properly receive incoming forwarded connections in some cases (use OpenSSH as workaround)

## Getting Help

If you encounter issues not covered in this guide:

1. **Check Logs**: Enable "Port Forward" filter in Diagnostic Logs
2. **Test with OpenSSH**: Verify SSH server configuration works with standard `ssh -R`
3. **Report Issues**: File a bug report on GitHub with:
   - ShadowTerm version
   - iOS/iPadOS version
   - Remote server OS and SSH version
   - Configuration details
   - Relevant log excerpts
   - Steps to reproduce

## Additional Resources

- [OpenSSH Manual: ssh(1) - Port Forwarding](https://man.openbsd.org/ssh)
- [SSH Port Forwarding Tutorial](https://www.ssh.com/academy/ssh/tunneling/example)
- [RFC 4254 - SSH Connection Protocol](https://tools.ietf.org/html/rfc4254#section-7)

## License

This guide is part of the ShadowTerm project. See [LICENSE](Resources/LICENSE) for details.