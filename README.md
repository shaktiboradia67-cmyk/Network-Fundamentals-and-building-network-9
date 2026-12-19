# Network-Fundamentals-and-building-network-9
# Q1.<p>Block ping leaving your laptop, as a remote-staff rule for a fictional CA firm, Navkar Tax Associates. In an Administrator terminal, create the outbound rule 'tops_block_ping_out' with `netsh advfirewall firewall add rule` to block ICMPv4 echo requests, make `ping` to your default gateway fail, then disable the rule and show ping working again. Save commands and outputs in 'firewall_proof.txt'. Hint: Use `protocol=icmpv4:8,any`. Constraint: Never switch off a firewall profile; only add and disable your own rules.</p>
Ans.> # Navkar Tax Associates – Outbound Firewall Rule Configuration

**Project:** Remote Staff Firewall Security  
**Rule Name:** `tops_block_ping_out`  
**Operating System:** Windows  
**Tool:** Windows Defender Firewall with Advanced Security (`netsh`)

## 1. Objective

To configure an outbound Windows Firewall rule for the fictional CA firm Navkar Tax Associates.

The objective is to block outgoing ICMPv4 Echo Requests from the laptop, verify that ping to the default gateway fails, then disable the created rule and verify that ping works again.

The Windows Firewall profiles must remain enabled throughout the practical.

## 2. Open Administrator Terminal

1. Open the Windows Start menu.
2. Search for Command Prompt.
3. Right-click Command Prompt.
4. Select Run as administrator.

## 3. Create the Outbound Firewall Rule

Execute the following command in Administrator Command Prompt:

```cmd
netsh advfirewall firewall add rule name="tops_block_ping_out" dir=out action=block protocol=icmpv4:8,any
```

Expected result:

```text
Ok.
```

This rule blocks outbound ICMPv4 Echo Request packets.

## 4. Verify the Firewall Rule

Execute:

```cmd
netsh advfirewall firewall show rule name="tops_block_ping_out"
```

Verify that the rule has:
- Rule name: tops_block_ping_out
- Direction: Out
- Action: Block
- Protocol: ICMPv4 Echo Request

**Actual Output:**

[Paste the actual firewall rule output here.]

## 5. Test Ping While the Rule Is Enabled

First identify the default gateway:

```cmd
ipconfig
```

Find the Default Gateway under the active network adapter.

Now execute:

```cmd
ping YOUR_DEFAULT_GATEWAY
```

Replace `YOUR_DEFAULT_GATEWAY` with the actual gateway address.

Expected result: Ping should fail while the outbound blocking rule is enabled.

Typical Windows message:

```text
Request timed out.
```

**Actual Output:**

[Paste the actual failed ping output here.]

## 6. Disable the Created Firewall Rule

Execute:

```cmd
netsh advfirewall firewall set rule name="tops_block_ping_out" new enable=no
```

Expected result:

```text
Updated 1 rule(s).
Ok.
```

This disables only the rule created for this practical. It does not disable any Windows Firewall profile.

## 7. Verify Ping After Disabling the Rule

Execute the same ping command again:

```cmd
ping YOUR_DEFAULT_GATEWAY
```

Expected result: Ping should work again if the gateway is reachable and no other firewall or network rule blocks ICMP.

Typical successful output:

```text
Reply from [gateway IP]: bytes=32 time<1ms TTL=64
```

**Actual Output:**

[Paste the actual successful ping output here.]

## 8. Verify Firewall Profiles

Execute:

```cmd
netsh advfirewall show allprofiles
```

Verify that the Domain, Private and Public firewall profiles remain enabled.

**Actual Output:**

[Paste the actual firewall profile output here.]

## 9. Commands Summary

| Step | Command | Purpose |
|---|---|---|
| 1 | `ipconfig` | Find the default gateway |
| 2 | `netsh advfirewall firewall add rule name="tops_block_ping_out" dir=out action=block protocol=icmpv4:8,any` | Create outbound ICMP block rule |
| 3 | `netsh advfirewall firewall show rule name="tops_block_ping_out"` | Verify the rule |
| 4 | `ping YOUR_DEFAULT_GATEWAY` | Test ping while blocked |
| 5 | `netsh advfirewall firewall set rule name="tops_block_ping_out" new enable=no` | Disable the created rule |
| 6 | `ping YOUR_DEFAULT_GATEWAY` | Verify ping restoration |
| 7 | `netsh advfirewall show allprofiles` | Verify firewall profiles remain enabled |

## 10. Conclusion

An outbound Windows Firewall rule named `tops_block_ping_out` was created to block ICMPv4 Echo Requests from the laptop.

The practical verifies that ping to the default gateway is blocked while the rule is enabled and restored after the rule is disabled.

All Windows Firewall profiles remain enabled. Only the custom rule created for this practical is disabled at the end.

**Submission File:** `firewall_proof.txt`
# Q2.<p>Block one program instead of a protocol: create the outbound rule 'tops_block_nslookup_out' with `program=` set to the full path of nslookup.exe, and show that `nslookup example.com` fails while `ping` to your gateway still works. Add both outputs to 'firewall_proof.txt'. Hint: nslookup.exe is in `C:\Windows\System32`, and a blocked lookup times out waiting for the DNS server.</p>
Ans.> # Navkar Tax Associates – Outbound Program Firewall Rule

## 1. Objective

To create an outbound Windows Firewall rule named `tops_block_nslookup_out` that blocks the `nslookup.exe` program from accessing the network.

The practical verifies that:
- `nslookup example.com` fails because the program is blocked.
- Ping to the default gateway continues to work.
- Windows Firewall profiles remain enabled.

## 2. Open Administrator Command Prompt

1. Open the Windows Start menu.
2. Search for Command Prompt.
3. Right-click and select Run as administrator.

## 3. Create the Outbound Program Rule

The full path of nslookup.exe is:

`C:\Windows\System32\nslookup.exe`

Execute:

```cmd
netsh advfirewall firewall add rule name="tops_block_nslookup_out" dir=out action=block program="C:\Windows\System32\nslookup.exe" enable=yes
```

Expected result:

```text
Ok.
```

## 4. Verify the Firewall Rule

Execute:

```cmd
netsh advfirewall firewall show rule name="tops_block_nslookup_out"
```

Verify the following:
- Rule name: tops_block_nslookup_out
- Direction: Out
- Action: Block
- Program: C:\Windows\System32\nslookup.exe
- Enabled: Yes

**Actual Output:**

[Paste the actual firewall rule output here.]

## 5. Test DNS Lookup

Execute:

```cmd
nslookup example.com
```

Expected result: The DNS lookup should fail or time out while the outbound program-blocking rule is enabled.

Typical output may contain:

```text
DNS request timed out.
timeout was 2 seconds.
```

**Actual Output:**

[Paste the actual nslookup output here.]

## 6. Test Ping to the Default Gateway

First identify the gateway:

```cmd
ipconfig
```

Find the Default Gateway under the active network adapter.

Then execute:

```cmd
ping YOUR_DEFAULT_GATEWAY
```

Replace `YOUR_DEFAULT_GATEWAY` with your actual gateway address.

Expected result: Ping should continue working because the rule blocks only nslookup.exe, not ICMP traffic generated by ping.exe.

**Actual Output:**

[Paste the actual successful ping output here.]

## 7. Verify Firewall Profiles

Execute:

```cmd
netsh advfirewall show allprofiles
```

Verify that the Domain, Private and Public firewall profiles remain enabled.

**Actual Output:**

[Paste the actual firewall profile output here.]

## 8. Commands Summary

| Command | Purpose |
|---|---|
| `ipconfig` | Find the default gateway |
| `netsh advfirewall firewall add rule name="tops_block_nslookup_out" dir=out action=block program="C:\Windows\System32\nslookup.exe" enable=yes` | Block outbound nslookup.exe |
| `netsh advfirewall firewall show rule name="tops_block_nslookup_out"` | Verify the firewall rule |
| `nslookup example.com` | Test DNS lookup |
| `ping YOUR_DEFAULT_GATEWAY` | Verify ping still works |
| `netsh advfirewall show allprofiles` | Check firewall profile status |

## 9. Conclusion

An outbound Windows Firewall program rule named `tops_block_nslookup_out` was created to block network communication from nslookup.exe.

The expected test results demonstrate that DNS lookup using nslookup fails while ping to the default gateway continues to work.

The firewall profiles remain enabled throughout the practical. Only the specified program is blocked by the custom outbound rule.

**Submission File:** `firewall_proof.txt`
# Q3.<p>Allow one trusted colleague to ping your laptop: connect your laptop and one helper's device to your own phone hotspot, show that the helper's ping to you fails, then create the inbound rule 'tops_allow_ping_in' with `action=allow`, ICMPv4 echo and `remoteip=` set to the helper's address, and show the helper's ping now succeeds. Add both results to 'firewall_proof.txt'. Hint: Read the helper's address from their `ipconfig`. Constraint: One helper, and only on your own hotspot.</p>
Ans.> # Navkar Tax Associates – Allow Ping from One Trusted Colleague

## 1. Objective

To allow one trusted colleague to send ICMPv4 ping requests to the laptop using a Windows Defender Firewall inbound rule.

The practical uses the user's own mobile phone hotspot. Only one helper device is allowed to ping the laptop.

**Firewall Rule Name:** `tops_allow_ping_in`

## 2. Network Setup

1. Enable the mobile hotspot on your own phone.
2. Connect your laptop to your phone's hotspot.
3. Connect one trusted helper's device to the same hotspot.
4. Ensure both devices are connected to the same hotspot network.

## 3. Find the Helper's IP Address

On the helper's device, open Command Prompt and execute:

```cmd
ipconfig
```

Find the IPv4 Address under the active Wi-Fi adapter.

**Helper's IPv4 Address:** `[Enter helper's actual IPv4 address]`

On your laptop, execute:

```cmd
ipconfig
```

Find and record your laptop's IPv4 address.

**Laptop's IPv4 Address:** `[Enter laptop's actual IPv4 address]`

## 4. Test Ping Before Creating the Rule

On the helper's device, execute:

```cmd
ping YOUR_LAPTOP_IP
```

Replace `YOUR_LAPTOP_IP` with your laptop's actual IPv4 address.

Expected result: The ping should fail because incoming ICMPv4 Echo Requests are not yet allowed by the firewall.

**Actual Output – Before Rule:**

[Paste the helper's actual failed ping output here.]

## 5. Create the Inbound Firewall Rule

On your laptop, open Command Prompt as Administrator.

Replace `HELPER_IP` with the helper's actual IPv4 address and execute:

```cmd
netsh advfirewall firewall add rule name="tops_allow_ping_in" dir=in action=allow protocol=icmpv4:8,any remoteip=HELPER_IP
```

Expected result:

```text
Ok.
```

This rule:
- Allows inbound ICMPv4 Echo Requests.
- Applies only to the specified helper IP address.
- Does not allow all devices to ping the laptop.
- Does not disable any Windows Firewall profile.

## 6. Verify the Firewall Rule

Execute on your laptop:

```cmd
netsh advfirewall firewall show rule name="tops_allow_ping_in"
```

Verify:
- Rule name: tops_allow_ping_in
- Direction: In
- Action: Allow
- Protocol: ICMPv4 Echo Request
- Remote IP: Helper's IPv4 address

**Actual Output:**

[Paste the actual firewall rule output here.]

## 7. Test Ping After Creating the Rule

On the helper's device, execute the same command again:

```cmd
ping YOUR_LAPTOP_IP
```

Expected result: The helper's ping should now succeed, provided both devices can communicate over the hotspot and no other firewall or network setting blocks the traffic.

**Actual Output – After Rule:**

[Paste the helper's actual successful ping output here.]

## 8. Verify Windows Firewall Profiles

On your laptop, execute:

```cmd
netsh advfirewall show allprofiles
```

Verify that the Domain, Private and Public firewall profiles remain enabled.

**Actual Output:**

[Paste the actual firewall profile output here.]

## 9. Test Summary

| Test | Expected Result |
|---|---|
| Helper pings laptop before rule | Failure |
| Create inbound ICMPv4 allow rule | Successful |
| Helper pings laptop after rule | Success |
| Firewall profiles | Remain enabled |

## 10. Conclusion

An inbound Windows Firewall rule named `tops_allow_ping_in` was created to allow ICMPv4 Echo Requests from one trusted colleague.

The helper's IP address was specified using the `remoteip` parameter, restricting the rule to that device.

The practical demonstrates that the helper's ping is initially blocked and is expected to succeed after the scoped inbound rule is created.

The laptop remains connected to its own mobile hotspot, and all Windows Firewall profiles remain enabled.

**Submission File:** `firewall_proof.txt`
# Q4.<p>Finish by exporting your firewall policy with `netsh advfirewall export "ca_firewall_backup.wfw"` and saving `netsh advfirewall firewall show rule name=...` output for your three rules in 'firewall_proof.txt'. Then delete the three rules with `netsh advfirewall firewall delete rule name=...` and show that ping and `nslookup` work again. Submit the proof file and 'ca_firewall_backup.wfw'.</p>
Ans.> # Navkar Tax Associates – Firewall Policy Backup and Cleanup

## 1. Objective

To export the Windows Defender Firewall policy, record the configuration of three custom firewall rules, delete those rules and verify that ping and DNS lookup work again.

### Three Custom Firewall Rules

| Rule Name | Purpose |
|---|---|
| tops_block_ping_out | Blocks outbound ICMPv4 Echo Requests |
| tops_block_nslookup_out | Blocks outbound nslookup.exe |
| tops_allow_ping_in | Allows inbound ping from one trusted helper |

## 2. Export Firewall Policy Backup

Open Command Prompt as Administrator.

Execute:

```cmd
netsh advfirewall export "ca_firewall_backup.wfw"
```

Expected result:

```text
Ok.
```

The firewall policy backup will be saved as:

`ca_firewall_backup.wfw`

**Backup Command Output:**

[Paste the actual export command output here.]

## 3. Record the Three Firewall Rules

Before deleting the rules, execute the following commands and save their outputs.

### Rule 1: tops_block_ping_out

```cmd
netsh advfirewall firewall show rule name="tops_block_ping_out"
```

**Actual Output:**

[Paste the actual rule output here.]

### Rule 2: tops_block_nslookup_out

```cmd
netsh advfirewall firewall show rule name="tops_block_nslookup_out"
```

**Actual Output:**

[Paste the actual rule output here.]

### Rule 3: tops_allow_ping_in

```cmd
netsh advfirewall firewall show rule name="tops_allow_ping_in"
```

**Actual Output:**

[Paste the actual rule output here.]

## 4. Delete the Three Custom Firewall Rules

Execute the following commands in Administrator Command Prompt.

### Delete Outbound Ping Blocking Rule

```cmd
netsh advfirewall firewall delete rule name="tops_block_ping_out"
```

### Delete Outbound nslookup Blocking Rule

```cmd
netsh advfirewall firewall delete rule name="tops_block_nslookup_out"
```

### Delete Inbound Ping Allow Rule

```cmd
netsh advfirewall firewall delete rule name="tops_allow_ping_in"
```

Expected result for each command:

```text
Deleted 1 rule(s).
Ok.
```

**Actual Deletion Outputs:**

[Paste all three actual deletion command outputs here.]

## 5. Verify Ping Works Again

Find the default gateway using:

```cmd
ipconfig
```

Execute:

```cmd
ping YOUR_DEFAULT_GATEWAY
```

Replace `YOUR_DEFAULT_GATEWAY` with the actual default gateway address.

Expected result: Ping should work again after the outbound ICMP blocking rule has been deleted.

**Actual Ping Output:**

[Paste the actual successful ping output here.]

## 6. Verify DNS Lookup Works Again

Execute:

```cmd
nslookup example.com
```

Expected result: The DNS lookup should return DNS response information, provided the network and DNS server are reachable.

**Actual nslookup Output:**

[Paste the actual successful nslookup output here.]

## 7. Verify Firewall Profiles

Execute:

```cmd
netsh advfirewall show allprofiles
```

Verify that all firewall profiles remain enabled.

**Actual Output:**

[Paste the actual firewall profile output here.]

## 8. Final Verification Summary

| Activity | Expected Result |
|---|---|
| Export firewall policy | Successful |
| Record all three firewall rules | Completed |
| Delete tops_block_ping_out | Successful |
| Delete tops_block_nslookup_out | Successful |
| Delete tops_allow_ping_in | Successful |
| Ping default gateway | Successful |
| DNS lookup using nslookup | Successful |
| Firewall profiles | Remain enabled |

## 9. Submission Files

1. `firewall_proof.txt` – Firewall backup, rule details, deletion outputs and final connectivity test results.
2. `ca_firewall_backup.wfw` – Exported Windows Defender Firewall policy backup.

## 10. Conclusion

The Windows Defender Firewall policy was exported to a backup file before removing the three custom firewall rules.

The configuration of each rule was recorded for verification. All three custom rules were then deleted, and ping and DNS lookup were tested again.

The practical demonstrates firewall policy backup, rule inspection, rule deletion and network connectivity verification without disabling any Windows Firewall profile.
