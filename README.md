# OpenVPN with pfSense HA/CARP: Complete Configuration & Troubleshooting Guide

**Status**: ✅ SOLVED | Date: December 9, 2025 | pfSense 2.7.2 | OpenVPN Client Export 1.9.2

---

## Executive Summary

Configuring OpenVPN on a pfSense High Availability (HA) cluster with CARP Virtual IPs (VIPs) requires careful attention to **three critical components that must work together**:

1. **Firewall rule** on WAN interface explicitly allowing traffic to the CARP VIP
2. **Custom OpenVPN directives** forcing the daemon to bind specifically to the CARP address
3. **Outbound NAT rules** ensuring all traffic uses the CARP VIP for consistency

**Missing any one of these causes TLS handshake failures.** The error manifests as "TLS key negotiation failed to occur within 60 seconds" because either the client can't reach the OpenVPN daemon, or the daemon responds from the wrong IP address, breaking the TLS negotiation.

### Key Lessons Learned

| Problem | Root Cause | Solution | Impact |
|---------|-----------|----------|--------|
| TLS handshake timeout | OpenVPN binding to physical IP (.131/.132) instead of CARP VIP (.130) | Add `local` and `bind` directives in Custom Options | **CRITICAL** |
| Connection reaches IP but no response | Missing WAN firewall rule | Add UDP 1194 rule to CARP destination | **CRITICAL** |
| Response from wrong IP (.131 instead of .130) | Master node responding through physical interface | Combine firewall rule + bind directive | **HIGH** |
| NAT conflicts with tunnel traffic | Hybrid NAT not covering OpenVPN subnet | Add explicit outbound NAT rule for tunnel subnet | **MEDIUM** |

---

## Problem Statement

When attempting to connect an OpenVPN client to a pfSense HA cluster using CARP failover, the connection fails at the TLS handshake phase with this error:

```
TLS Error: TLS key negotiation failed to occur within 60 seconds
TLS Error: TLS handshake failed
SIGUSR1[soft,tls-error] received, process restarting
```

Packet captures revealed the root cause: **clients sent connection requests to the CARP VIP (203.0.113.50) but received responses from the physical IP (203.0.113.51 or 203.0.113.52)**, breaking the TLS handshake.

---

## Configuration Reference

For reference, this guide uses this configuration (use your own IPs):

- **CARP VIP**: 203.0.113.50 (virtual IP for failover)
- **pfSense1 (MASTER)**: 203.0.113.51
- **pfSense2 (BACKUP)**: 203.0.113.52
- **WAN Gateway/Next-Hop**: 203.0.113.1
- **OpenVPN Tunnel Subnet**: 172.16.0.0/24
- **Local Networks**: 10.0.10.0/24, 10.0.11.0/24, 10.0.12.0/24
- **NAT Mode**: Hybrid Outbound NAT
- **OpenVPN Protocol**: UDP port 1194

---

## Part 1: OpenVPN Server Configuration (Both Nodes)

### Step 1.1: Configure OpenVPN Server on Primary

1. Navigate to **VPN → OpenVPN → Server**

2. Click your OpenVPN server instance to edit (or create if new)

3. **General Settings** (critical fields):
   - **Server Certificate**: Select a valid, non-expired certificate
   - **CA Certificate**: Select the matching CA
   - **DH Parameters**: Properly generated (2048 or 4096 bit)
   - **Disable this instance**: Unchecked

4. **Network Settings**:
   - **Interface**: Select CARP interface (or WAN)
   - **Protocol**: UDP (recommended for performance)
   - **Port**: 1194
   - **IPv4 Tunnel Network**: 172.16.0.0/24
   - **IPv4 Local Networks**: 10.0.10.0/24, 10.0.11.0/24, 10.0.12.0/24

5. **CRITICAL: Scroll to "Custom options" field and add these directives**:

   ```
   local 203.0.113.50
   bind 203.0.113.50
   socket-flags TCP_NODELAY
   ```

   **Explanation**:
   - `local 203.0.113.50` — Listen on CARP VIP, not physical interface
   - `bind 203.0.113.50` — Explicitly bind to this IP, preventing fallback to physical interface
   - `socket-flags TCP_NODELAY` — Reduces latency on connections

6. Click **Save**

7. Go to **Status → Services**

8. Find **OpenVPN** and click **Stop** (wait 5 seconds)

9. Click **Start** and wait for green indicator

10. **Verify binding**:

    ```bash
    sockstat -4 -u | grep 1194
    ```

    Should show:
    ```
    root     openvpn   12345  4  udp4  203.0.113.50:1194  *:*
    ```

    If it shows 203.0.113.51 or 203.0.113.52, the binding failed. Check logs:
    ```bash
    clog /var/log/openvpn.log | tail -50
    ```

### Step 1.2: Configure OpenVPN Server on Secondary

Replicate the **exact same configuration** on the secondary node:

1. SSH into or log into **pfSense2 (203.0.113.52)**

2. Navigate to **VIP → OpenVPN → Server**

3. **Copy ALL settings from primary**, including:
   - Same server certificate
   - Same CA certificate
   - Same tunnel network (172.16.0.0/24)
   - Same local networks (10.0.10.0/24, 10.0.11.0/24, 10.0.12.0/24)

4. **CRITICAL: Add the same Custom options**:

   ```
   local 203.0.113.50
   bind 203.0.113.50
   socket-flags TCP_NODELAY
   ```

5. Click **Save**

6. Go to **Status → Services**

7. Stop and start OpenVPN

8. Verify binding shows **203.0.113.50:1194** (not 203.0.113.52)

**Note**: Configuration sync via XMLRPC does NOT sync OpenVPN server settings. Both nodes must be configured manually.

---

## Part 2: Firewall Rules Configuration

### Step 2.1: Add WAN Firewall Rule for OpenVPN (Primary)

This rule explicitly allows inbound OpenVPN traffic to the CARP VIP.

1. Navigate to **Firewall → Rules → WAN**

2. Click **Add** at the top to create new rule at the top of the list

3. **Configure these fields**:

   **General**:
   - **Disabled**: Unchecked
   - **Action**: Pass
   - **Quick**: Checked
   - **Interface**: WAN
   - **Direction**: In
   - **Address Family**: IPv4
   - **Protocol**: UDP

   **Source**:
   - **Type**: Any

   **Destination**:
   - **Type**: Single IP (IMPORTANT: Not "WAN address")
   - **Address**: Manually type `203.0.113.50` (your CARP VIP)
   - **Port or Range**: `1194`

   **Advanced Options**:
   - **Gateway**: `CARP_VIP_GW` (we'll create this next)

   **Description**: `OpenVPN CARP VIP - UDP 1194`

4. Click **Save**

5. Click **Apply Changes**

### Step 2.2: Create CARP Gateway (Primary)

The gateway forces return traffic through the CARP VIP instead of the physical interface.

1. Navigate to **System → Routing → Gateways**

2. Click **Add** to create new gateway

3. **Configure**:

   **Name**: `CARP_VIP_GW` (or similar)

   **Interface**: Select WAN from dropdown

   **Address Family**: IPv4

   **Gateway**: Manually type `203.0.113.50` (your CARP VIP)

   **Description**: `CARP VIP Gateway for return traffic`

   **Disable this gateway**: Unchecked

   **Monitor**: Leave blank (CARP self-monitors)

4. Click **Save**

5. Click **Apply Changes**

6. **Verify status** - should show **Online** (green checkmark) within 10 seconds

### Step 2.3: Apply Gateway to OpenVPN WAN Rule

1. Go back to **Firewall → Rules → WAN**

2. Find the OpenVPN UDP 1194 rule you created

3. Click **Edit**

4. Scroll to **Advanced Options**

5. Set **Gateway** dropdown to: `CARP_VIP_GW`

6. Click **Save**

7. Click **Apply Changes**

### Step 2.4: Verify Rules on Secondary

Wait 10-15 seconds for XMLRPC synchronization, then verify on secondary:

1. Log into **pfSense2 (203.0.113.52)**

2. Check **Firewall → Rules → WAN** — the OpenVPN rule should be there with `CARP_VIP_GW` gateway

3. Check **System → Routing → Gateways** — `CARP_VIP_GW` should be there and showing **Online**

If they're missing, XMLRPC sync failed. Copy them manually to the secondary.

---

## Part 3: Outbound NAT Configuration

### Step 3.1: Add OpenVPN Tunnel NAT Rule (Primary)

Ensure OpenVPN tunnel traffic exits through the CARP VIP with consistent port mapping.

1. Navigate to **Firewall → NAT → Outbound**

2. Verify **Mode** is set to **Hybrid Outbound NAT**

3. Click **Add** at the top to create rule at the top of Mappings

4. **Configure**:

   **General Settings**:
   - **Disabled**: Unchecked
   - **Do not NAT**: Unchecked
   - **Interface**: WAN
   - **Address Family**: IPv4
   - **Protocol**: Any

   **Source**:
   - **Type**: Network
   - **Address**: `172.16.0.0/24` (your OpenVPN tunnel subnet)
   - **Port**: Leave blank

   **Destination**:
   - **Type**: Any
   - **Address**: Leave blank
   - **Port**: Leave blank

   **Translation**:
   - **Address**: Select from dropdown: `203.0.113.50 (WAN_CARP)`
   - **Port or Range**: Leave blank
   - **Static Port**: **CHECKED** ← CRITICAL for UDP stability

   **Description**: `OpenVPN tunnel 172.16.0.0/24 to CARP VIP`

5. Click **Save**

6. Click **Apply Changes**

### Step 3.2: Add LAN NAT Rules (If Not Already Present)

Ensure your LAN traffic also uses the CARP VIP for consistency.

1. In **Firewall → NAT → Outbound**, click **Add** again

2. **For LAN 1 (10.0.10.0/24)**:

   **Source**: Network - `10.0.10.0/24`
   **Destination**: Any
   **Translation Address**: `203.0.113.50 (WAN_CARP)`
   **Static Port**: Unchecked
   **Description**: `LAN 10.0.10.0/24 to CARP VIP`

3. **For LAN 2 (10.0.11.0/24)** (if applicable):

   **Source**: Network - `10.0.11.0/24`
   **Destination**: Any
   **Translation Address**: `203.0.113.50 (WAN_CARP)`
   **Static Port**: Unchecked
   **Description**: `LAN 10.0.11.0/24 to CARP VIP`

4. **For LAN 3 (10.0.12.0/24)** (if applicable):

   **Source**: Network - `10.0.12.0/24`
   **Destination**: Any
   **Translation Address**: `203.0.113.50 (WAN_CARP)`
   **Static Port**: Unchecked
   **Description**: `LAN 10.0.12.0/24 to CARP VIP`

5. Click **Apply Changes**

### Step 3.3: Verify NAT Rule Order (Primary)

Rules should be in this order (top to bottom):

1. OpenVPN tunnel 172.16.0.0/24 to CARP VIP ← NEW
2. LAN 10.0.10.0/24 to CARP VIP ← NEW
3. LAN 10.0.11.0/24 to CARP VIP ← NEW (if applicable)
4. LAN 10.0.12.0/24 to CARP VIP ← NEW (if applicable)
5. Existing DMZ/MGMT/VIRT rules
6. Automatic rules (gray background)

If order is incorrect, use drag handles to reorder.

### Step 3.4: Verify on Secondary

Wait 10-15 seconds, then check **Firewall → NAT → Outbound** on secondary. The new rules should be there via XMLRPC sync.

---

## Part 4: Export OpenVPN Client Configuration

### Step 4.1: Export from Primary

1. Navigate to **VPN → OpenVPN → Client Export**

2. In **Host Name Resolution**, select **Other** from dropdown

3. Manually type: `203.0.113.50` (your CARP VIP)

4. In **Inline Configurations** section, click **Most Clients**

5. Save the downloaded `.ovpn` file

### Step 4.2: Client Configuration

**On Windows 11**:

1. Open OpenVPN GUI (right-click system tray icon)

2. Select **Import** → select the `.ovpn` file

3. Connect via the GUI or command line:
   ```bash
   openvpn --config your-config.ovpn
   ```

4. Enter pfSense username and password when prompted

**On Ubuntu**:

1. Install dependencies:
   ```bash
   sudo apt install openvpn network-manager-openvpn network-manager-openvpn-gnome
   ```

2. Use Network Manager or command line:
   ```bash
   sudo openvpn --config your-config.ovpn
   ```

---

## Part 5: Verification & Testing

### Step 5.1: Verify Connection from Client

```bash
# Check assigned IP (should be in 172.16.0.0/24 range)
ipconfig              # Windows
ifconfig              # Linux/Mac

# Verify you can reach local networks
ping 10.0.10.1        # LAN 1 gateway
ping 10.0.11.1        # LAN 2 gateway
ping 10.0.12.1        # LAN 3 gateway

# Verify external connectivity
ping 8.8.8.8
tracert 8.8.8.8       # Windows - check return path uses .50
```

### Step 5.2: Verify Packet Flow (pfSense)

SSH into pfSense and capture OpenVPN traffic:

```bash
# Capture incoming OpenVPN connections
tcpdump -i em0 'port 1194 and udp' -n
```

Expected output:
```
YOUR_CLIENT_IP.xxxxx > 203.0.113.50.1194: UDP, length 54
203.0.113.50.1194 > YOUR_CLIENT_IP.xxxxx: UDP, length 66  ← BOTH directions from .50!
```

If you see responses from 203.0.113.51 or 203.0.113.52, the `bind` directive isn't working.

### Step 5.3: Verify OpenVPN Daemon Binding

```bash
# Check OpenVPN is bound to correct address
sockstat -4 -u | grep 1194
# Expected: root     openvpn   12345  4  udp4  203.0.113.50:1194  *:*
```

### Step 5.4: Test HA Failover

1. **Maintain OpenVPN connection from client**

2. **On Primary pfSense**, stop OpenVPN:
   ```bash
   service openvpn stop
   ```

3. **Client should disconnect briefly, then reconnect automatically** within 10-20 seconds

4. **Verify secondary is now responding** (check CARP status shows secondary as MASTER)

5. **Restart OpenVPN on primary**:
   ```bash
   service openvpn start
   ```

6. **Primary should become MASTER again** (if configured)

7. **Client connection should remain stable throughout**

If failover works without client disconnection, your HA setup is correct.

---

## Troubleshooting Checklist

### Symptom: TLS Handshake Timeout

**Check these in order**:

- [ ] OpenVPN daemon running? `ps aux | grep openvpn`
- [ ] Daemon bound to 203.0.113.50? `sockstat -4 -u | grep 1194`
- [ ] WAN firewall rule exists? `Firewall → Rules → WAN` (look for 1194 rule)
- [ ] Custom options include `bind 203.0.113.50`? `VIP → OpenVPN → Server`
- [ ] Both nodes have same custom options?
- [ ] CARP_VIP_GW gateway shows **Online**? `System → Routing → Gateways`

### Symptom: Response from Wrong IP (.51/.52 instead of .50)

**This means**:
- Custom options missing `bind` directive
- OR daemon not restarted after adding custom options
- OR secondary not configured with same custom options

**Fix**:
1. Add/verify `bind 203.0.113.50` in custom options
2. Restart OpenVPN: `Status → Services → OpenVPN → Stop → Start`
3. Verify with `sockstat -4 -u | grep 1194`

### Symptom: Firewall Rules Missing on Secondary

This is normal if XMLRPC sync is not enabled or not working. Manually add rules to secondary node.

### Symptom: Client Disconnects During Failover

This indicates:
- Secondary node doesn't have OpenVPN configured
- OR secondary node's custom options missing `bind` directive
- OR CARP failover speed too slow

**Fix**: Replicate all OpenVPN server configuration identically on both nodes.

---

## Critical Configuration Summary

| Component | Setting | Value | Why Critical |
|-----------|---------|-------|--------------|
| OpenVPN Custom Options | `local` | 203.0.113.50 | Tell daemon which IP to listen on |
| OpenVPN Custom Options | `bind` | 203.0.113.50 | Force binding, prevent physical IP fallback |
| OpenVPN Custom Options | `socket-flags` | TCP_NODELAY | Optimize connection latency |
| WAN Firewall Rule | Protocol | UDP | OpenVPN default protocol |
| WAN Firewall Rule | Destination | Single IP: 203.0.113.50 | **NOT** "WAN address" — must be explicit CARP VIP |
| WAN Firewall Rule | Port | 1194 | OpenVPN default port |
| WAN Firewall Rule | Gateway | CARP_VIP_GW | Forces return traffic through CARP VIP |
| Outbound NAT | Source | 172.16.0.0/24 | OpenVPN tunnel subnet |
| Outbound NAT | Translation | 203.0.113.50 | Ensures tunnel traffic uses CARP VIP |
| Outbound NAT | Static Port | Checked | **CRITICAL for UDP** — maintains connection stability |
| CARP Gateway | Address | 203.0.113.50 | Enables reply-to functionality |
| Both Nodes | OpenVPN Config | Identical | Seamless failover requires matching config |

---

## Common Mistakes to Avoid

❌ **Don't** use "WAN address" in firewall rule destination — must be "Single IP" with manual entry of CARP VIP

❌ **Don't** forget the `bind` directive — `local` alone is insufficient on master node

❌ **Don't** configure OpenVPN only on primary — secondary must have identical config for failover

❌ **Don't** forget the WAN firewall rule — even with correct OpenVPN binding, you need explicit allow rule

❌ **Don't** use Manual outbound NAT unless you understand full implications — Hybrid mode is sufficient with explicit rules

❌ **Don't** skip the Static Port setting on OpenVPN tunnel NAT rule — UDP connections become unstable

❌ **Don't** expect XMLRPC to sync OpenVPN server settings — these must be configured manually on each node

---

## Why This Configuration Works

1. **`local` + `bind` directives**: Force OpenVPN daemon to listen exclusively on CARP VIP, not physical interface
2. **WAN firewall rule with CARP destination**: Explicitly allows inbound traffic to CARP VIP, not just "any WAN address"
3. **CARP_VIP_GW with reply-to**: Forces return packets back through CARP VIP gateway, ensuring symmetric path
4. **Outbound NAT rules**: Ensure internal traffic always appears to come from CARP VIP
5. **Identical secondary config**: When primary fails, secondary already knows to listen on .50, enabling seamless failover

**All five components must work together.** Removing any one breaks the connection.

---

## References

- pfSense Documentation: High Availability Configuration
- pfSense Documentation: CARP & Virtual IPs
- pfSense Documentation: Outbound NAT
- OpenVPN Documentation: Server Configuration
- Community: pfSense Reddit - CARP HA with OpenVPN
- Tested on: pfSense 2.7.2, OpenVPN 2.6.7, OpenVPN Client Export 1.9.2

---

## Appendix: Packet Capture Analysis

### Before Fix (Broken State)

```
15:36:06.515558 IP 198.51.100.45.62472 > 203.0.113.50.1194: UDP, length 54
15:36:06.515745 IP 203.0.113.51.1194 > 198.51.100.45.62472: UDP, length 66
```

**Problem**: Client sends to .50, but receives from .51 (different address = TLS handshake fails)

### After Fix (Working State)

```
15:36:06.515558 IP 198.51.100.45.62472 > 203.0.113.50.1194: UDP, length 54
15:36:06.515745 IP 203.0.113.50.1194 > 198.51.100.45.62472: UDP, length 66
```

**Success**: Both send and receive from .50 (symmetric path = TLS handshake succeeds)

---

## Version History

| Date | Version | Changes |
|------|---------|---------|
| 2025-12-09 | 1.0 | Initial guide created based on successful HA/CARP/OpenVPN configuration |

---

**Last Updated**: December 9, 2025  
**Maintainer**: pfSense OpenVPN HA Community  
**License**: Open Documentation License
