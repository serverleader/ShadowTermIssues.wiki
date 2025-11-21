
A comprehensive guide to help you resolve SSH key authentication issues in ShadowTerm (iOS) and mShadowTerm (mobile).

## Table of Contents

- [Quick Start](#quick-start)
- [Supported Key Formats](#supported-key-formats)
- [Common Issues and Solutions](#common-issues-and-solutions)
- [Generating Compatible Keys](#generating-compatible-keys)
- [Converting Existing Keys](#converting-existing-keys)
- [Passphrase-Protected Keys](#passphrase-protected-keys)
- [Key Format Detection](#key-format-detection)
- [Advanced Troubleshooting](#advanced-troubleshooting)
- [Best Practices](#best-practices)

---

## Quick Start

If you're getting an "Unsupported private key format" error, follow these steps:

1. **Check your key format** - Open your private key file and look at the first line:
   ```
   -----BEGIN OPENSSH PRIVATE KEY-----  ✅ SUPPORTED
   -----BEGIN RSA PRIVATE KEY-----      ❌ NOT SUPPORTED (Legacy)
   -----BEGIN PRIVATE KEY-----          ❌ NOT SUPPORTED (PKCS#8)
   ```

2. **If your key is not in OpenSSH format**, convert it:
   ```bash
   ssh-keygen -p -f ~/.ssh/id_rsa -m RFC4716
   ```

3. **For new keys**, always use:
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   # or for RSA:
   ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
   ```

---

## Supported Key Formats

ShadowTerm uses the **Citadel SSH library** which supports the following key formats:

### ✅ Supported Formats

| Format | Header | Key Types | Notes |
|--------|--------|-----------|-------|
| **OpenSSH** | `-----BEGIN OPENSSH PRIVATE KEY-----` | RSA, Ed25519 | **Recommended** - Modern format |
| **OpenSSH (unencrypted)** | `-----BEGIN OPENSSH PRIVATE KEY-----` | RSA, Ed25519 | Best compatibility |

### ❌ Unsupported Formats

| Format | Header | Why Not Supported |
|--------|--------|-------------------|
| **Legacy RSA PEM** | `-----BEGIN RSA PRIVATE KEY-----` | Old format, needs conversion |
| **PKCS#8** | `-----BEGIN PRIVATE KEY-----` | Different encoding standard |
| **Encrypted PKCS#8** | `-----BEGIN ENCRYPTED PRIVATE KEY-----` | Different encoding standard |
| **PuTTY (.ppk)** | `PuTTY-User-Key-File-2` | Windows-specific format |

---

## Common Issues and Solutions

### Issue 1: "Unsupported private key format"

**Symptoms:**
- Error message when trying to connect
- Key starts with `-----BEGIN RSA PRIVATE KEY-----`

**Solution:**
Convert your key to OpenSSH format:

```bash
# Backup your original key first
cp ~/.ssh/id_rsa ~/.ssh/id_rsa.backup

# Convert to OpenSSH format
ssh-keygen -p -f ~/.ssh/id_rsa -m RFC4716

# The key format will now start with -----BEGIN OPENSSH PRIVATE KEY-----
```

**Note:** This command converts the key **in place** while keeping the same key material. Your public key and authorized servers don't need any changes.

---

### Issue 2: "This private key is encrypted with a passphrase"

**Symptoms:**
- You're prompted for a passphrase
- Authentication fails even with correct passphrase
- Error mentions encryption or passphrase

**Background:**
The current version of Citadel has limited support for passphrase-protected keys through its public API.

**Solutions (choose one):**

#### Option A: Remove Passphrase (Recommended for ShadowTerm)

```bash
# Backup first
cp ~/.ssh/id_rsa ~/.ssh/id_rsa.backup

# Remove passphrase (you'll be prompted for current passphrase)
ssh-keygen -p -f ~/.ssh/id_rsa -N ""
```

⚠️ **Security Note:** Only remove passphrases on devices you fully control. Consider using device encryption instead.

#### Option B: Create New Key Without Passphrase

```bash
# Generate new Ed25519 key without passphrase
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_shadowterm -N "" -C "shadowterm"

# Add to your servers
ssh-copy-id -i ~/.ssh/id_ed25519_shadowterm.pub user@your-server.com
```

#### Option C: Keep Passphrase (Future Support)

Future versions may support encrypted keys. For now, use one of the options above.

---

### Issue 3: Key Generated on macOS Not Working

**Symptoms:**
- Key was generated on macOS using default `ssh-keygen`
- Starts with `-----BEGIN OPENSSH PRIVATE KEY-----`
- Still getting "Unsupported" error

**Possible Causes:**
1. Key might be encrypted (has passphrase)
2. Key might be ECDSA (limited support)
3. Key file might be corrupted

**Solution:**

```bash
# Check if key is encrypted
head -20 ~/.ssh/id_rsa | grep -i "encrypted"

# Check key type
ssh-keygen -l -f ~/.ssh/id_rsa

# If it shows "ECDSA", generate RSA or Ed25519 instead:
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "your_email@example.com"

# Or RSA:
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_new -C "your_email@example.com"
```

---

### Issue 4: Invalid Key Format or Corrupted Key

**Symptoms:**
- Error says "invalid" or "malformed"
- Key looks incomplete or has strange characters

**Solution:**

1. **Verify key integrity:**
   ```bash
   # This should show your key fingerprint without errors
   ssh-keygen -l -f ~/.ssh/id_rsa
   ```

2. **Check for extra whitespace or line breaks:**
   ```bash
   # Key should have consistent line lengths (usually 64-70 characters)
   cat ~/.ssh/id_rsa
   ```

3. **If corrupted, restore from backup or generate new key:**
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_new -C "your_email"
   ```

---

## Generating Compatible Keys

### Recommended: Ed25519 (Most Modern)

```bash
# Generate Ed25519 key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Advantages:
# - Smaller keys
# - Faster operations
# - More secure than RSA
# - Better mobile performance
```

### Alternative: RSA 4096

```bash
# Generate RSA 4096-bit key
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Advantages:
# - Wider compatibility with older systems
# - Still secure with 4096 bits
```

### Custom Location

```bash
# Generate in custom location
ssh-keygen -t ed25519 -f ~/Documents/my_shadowterm_key -C "shadowterm"
```

---

## Converting Existing Keys

### From Legacy RSA PEM to OpenSSH

```bash
# Method 1: Convert in place
ssh-keygen -p -f ~/.ssh/id_rsa -m RFC4716

# Method 2: Create new file
ssh-keygen -p -f ~/.ssh/id_rsa_old -m RFC4716 -N "" > ~/.ssh/id_rsa_new
```

### From PuTTY (.ppk) to OpenSSH

If you're using Windows and have PuTTY keys:

```bash
# On Windows with PuTTY installed:
puttygen your_key.ppk -O private-openssh -o id_rsa

# On macOS/Linux:
# 1. Install putty-tools
brew install putty  # macOS
# or
sudo apt-get install putty-tools  # Linux

# 2. Convert
puttygen your_key.ppk -O private-openssh -o ~/.ssh/id_rsa
```

### From PKCS#8 to OpenSSH

```bash
# Convert PKCS#8 to OpenSSH
ssh-keygen -p -m RFC4716 -f ~/.ssh/id_rsa
```

---

## Passphrase-Protected Keys

### Understanding Passphrases

A passphrase adds an extra layer of encryption to your private key. While secure, they have trade-offs on mobile:

**Pros:**
- Extra security if device is compromised
- Industry best practice for shared systems

**Cons:**
- Current Citadel version has limited passphrase support
- Requires typing passphrase on mobile keyboard
- May not work with some SSH agents

### Checking If Your Key Is Encrypted

```bash
# Method 1: Try to view it (will prompt for passphrase if encrypted)
ssh-keygen -y -f ~/.ssh/id_rsa

# Method 2: Check the file content
head -20 ~/.ssh/id_rsa | grep -A5 "BEGIN"
# If you see "Proc-Type: 4,ENCRYPTED", it's encrypted
# Or check base64 content for encryption markers
```

### Removing a Passphrase

```bash
# You'll be prompted for the current passphrase
# Then press Enter when asked for new passphrase (to leave it empty)
ssh-keygen -p -f ~/.ssh/id_rsa

# Or specify empty passphrase directly:
ssh-keygen -p -f ~/.ssh/id_rsa -N ""
```

### Adding a Passphrase (Future Use)

```bash
# Add passphrase to unencrypted key
ssh-keygen -p -f ~/.ssh/id_rsa
# Enter new passphrase when prompted
```

---

## Key Format Detection

ShadowTerm automatically detects your key format. Here's what it looks for:

### Detection Process

1. **Header Check**: Identifies the key type from the header
2. **Content Analysis**: Decodes base64 to find key algorithm (RSA, Ed25519, ECDSA)
3. **Encryption Check**: Looks for encryption markers (AES, bcrypt)
4. **Validation**: Ensures key structure is valid

### Supported Algorithms

| Algorithm | Status | Notes |
|-----------|--------|-------|
| **RSA** | ✅ Fully Supported | Minimum 2048-bit, 4096-bit recommended |
| **Ed25519** | ✅ Fully Supported | Recommended for mobile |
| **ECDSA** | ⚠️ Limited Support | May work but not guaranteed |
| **DSA** | ❌ Not Supported | Deprecated algorithm |

---

## Advanced Troubleshooting

### Enable Debug Logging

To see detailed key parsing information:

1. Check the Xcode console when running in debug mode
2. Look for logs starting with `[SwiftRemoteShell]`
3. Key information includes:
   - Detected key format
   - Encryption status
   - Key length
   - Parsing attempts

Example debug output:
```
[SwiftRemoteShell] Detected key format: OpenSSH RSA format
[SwiftRemoteShell] Key is encrypted: false
[SwiftRemoteShell] Key length: 3434 characters
[SwiftRemoteShell] Successfully parsed RSA private key
```

### Testing Keys Manually

```bash
# Test if key works from command line
ssh -i ~/.ssh/id_rsa user@your-server.com

# Verbose mode to see authentication details
ssh -vvv -i ~/.ssh/id_rsa user@your-server.com

# Check key permissions (should be 600)
ls -la ~/.ssh/id_rsa
chmod 600 ~/.ssh/id_rsa  # Fix if needed
```

### Verify Key Pair Match

```bash
# Compare fingerprints (they should match)
ssh-keygen -lf ~/.ssh/id_rsa      # Private key
ssh-keygen -lf ~/.ssh/id_rsa.pub  # Public key

# Extract public key from private key
ssh-keygen -y -f ~/.ssh/id_rsa > /tmp/extracted.pub

# Compare with your actual public key
diff ~/.ssh/id_rsa.pub /tmp/extracted.pub
```

### Check Server-Side Configuration

Sometimes the issue is on the server:

```bash
# SSH to server and check authorized_keys
cat ~/.ssh/authorized_keys

# Verify permissions (very important!)
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

# Check SSH server logs
sudo tail -f /var/log/auth.log  # Debian/Ubuntu
sudo tail -f /var/log/secure    # CentOS/RHEL
```

---

## Best Practices

### ✅ Do This

1. **Use Ed25519 keys** for new key generation (smaller, faster, more secure)
2. **Use OpenSSH format** (`ssh-keygen` default since OpenSSH 7.8)
3. **Backup your keys** before making changes
4. **Use unique keys** for different devices/purposes
5. **Set proper permissions**:
   ```bash
   chmod 700 ~/.ssh
   chmod 600 ~/.ssh/id_rsa
   chmod 644 ~/.ssh/id_rsa.pub
   ```
6. **Use descriptive comments**: `ssh-keygen -t ed25519 -C "iPad-ShadowTerm-2024"`
7. **Test keys** on command line before adding to ShadowTerm

### ❌ Avoid This

1. **Don't use DSA keys** (deprecated and insecure)
2. **Don't use RSA < 2048 bits** (not secure enough)
3. **Don't share private keys** between users
4. **Don't commit keys to git** (even accidentally)
5. **Don't use legacy formats** unless required by old servers
6. **Don't ignore permissions warnings**

### 🔒 Security Recommendations

1. **Device Security**:
   - Enable device encryption (iOS does this by default)
   - Use Face ID/Touch ID to unlock ShadowTerm
   - Don't jailbreak devices with SSH keys

2. **Key Management**:
   - Use different keys for different security levels
   - Rotate keys periodically (e.g., annually)
   - Revoke compromised keys immediately:
     ```bash
     # Remove from servers
     ssh user@server "sed -i '/COMPROMISED_KEY/d' ~/.ssh/authorized_keys"
     ```

3. **For High Security Needs**:
   - Keep passphrase-protected keys on desktop/laptop
   - Use SSH agent forwarding from desktop
   - Use certificate-based SSH instead of keys
   - Consider hardware tokens (YubiKey) for critical systems

---

## Still Having Issues?

If you've tried everything above and still can't connect:

### 1. Gather Information

```bash
# Get key format
head -1 ~/.ssh/id_rsa

# Get key fingerprint
ssh-keygen -lf ~/.ssh/id_rsa

# Get key type details
ssh-keygen -l -v -f ~/.ssh/id_rsa

# Check if key is encrypted
openssl rsa -in ~/.ssh/id_rsa -check -noout 2>&1
```

### 2. Create a Minimal Test Case

```bash
# Generate fresh Ed25519 key
ssh-keygen -t ed25519 -f ~/test_key -N "" -C "test"

# Add to a test server
ssh-copy-id -i ~/test_key.pub user@test-server

# Test with this new key in ShadowTerm
```

### 3. Report the Issue

When reporting issues, include:

- **Key format** (first line of private key, without revealing the key)
- **Key type** (output of `ssh-keygen -lf your_key`)
- **Encryption status** (passphrase protected or not)
- **macOS/iOS version**
- **ShadowTerm version**
- **Any error messages** (from debug logs if possible)

**Example good report:**
```
Key starts with: -----BEGIN OPENSSH PRIVATE KEY-----
Key type: 4096 SHA256:abc123... (RSA)
Encryption: No passphrase
iOS version: 17.1
ShadowTerm version: 3.0.1
Error: "Failed to parse private key: invalid key format"
Debug log: [attached]
```

---

## Quick Reference

### Key Format Conversion Commands

```bash
# Legacy PEM → OpenSSH
ssh-keygen -p -f key_file -m RFC4716

# Remove passphrase
ssh-keygen -p -f key_file -N ""

# Add passphrase
ssh-keygen -p -f key_file

# Generate new Ed25519
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519

# Generate new RSA 4096
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa

# Extract public from private
ssh-keygen -y -f ~/.ssh/id_rsa > ~/.ssh/id_rsa.pub

# Check key fingerprint
ssh-keygen -lf ~/.ssh/id_rsa
```

### File Permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/config
```

---

## Additional Resources

- [OpenSSH Documentation](https://www.openssh.com/manual.html)
- [SSH Key Best Practices](https://wiki.mozilla.org/Security/Guidelines/OpenSSH)
- [Citadel SSH Library (GitHub)](https://github.com/orlandos-nl/Citadel)
- [ShadowTerm Issues](https://github.com/YOUR_REPO/issues)

---

## Changelog

### Version 3.0.1 (January 2025)
- ✅ Improved OpenSSH key format detection
- ✅ Added support for OpenSSH generic format
- ✅ Enhanced error messages with specific guidance
- ✅ Added encryption detection
- ✅ Updated to official Citadel library (v0.11.1)
- ⚠️ Passphrase-protected keys have limited support (working on it!)

---

**Last Updated:** January 2025
**Maintained by:** ShadowTerm Team

If this guide helped you, please star the repository! ⭐
