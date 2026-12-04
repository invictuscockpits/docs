# Set Up the Cockpit Network

**What you'll do:** give your PC a second IP address on the cockpit subnet so the manager can find your boards.

> [!NOTE]
> This page is for AIM boards. Open Hardware boards plug in over USB and need none of it; see [Open Hardware](open-hardware.md).

Your AIM boards and the manager talk to each other on a private subnet, `10.24.6.x`. Your PC needs to have the address `10.24.6.1` on the Ethernet adapter that's connected to the cockpit switch. With a separate port for the cockpit, your internet adapter (Wi-Fi or the port plugged into your router) isn't touched. If one Ethernet port carries both, read [Internet and the cockpit on one Ethernet port](#internet-and-the-cockpit-on-one-ethernet-port) first.

> [!NOTE]
> Cockpits set up before manager v1.5.0 used the older `192.168.100.x` range. Those boards keep working without any changes: the Fix button binds both cockpit addresses, and brand-new boards (which start on the older range until configured) are found automatically. New boards are assigned `10.24.6.x` addresses going forward. The range moved because `192.168.100.1` is also the diagnostic address of every cable modem, which caused conflicts for cable-internet households.

## Before you begin

- Your cockpit Ethernet adapter is physically connected to your PoE switch.
- The PoE switch is powered on.
- The manager is installed and running. See [Install the Manager](install-the-manager.md).

## Option A: Let the manager do it (recommended)

The manager checks your network configuration when it launches. If it detects that the cockpit adapter doesn't have the right IP, it shows an alert on the **Network** page.

![Network page alert "AIM network not configured" with an adapter picker and a Fix button](images/network-fix-banner.png)

1. Click the adapter name in the alert to confirm it's your cockpit adapter (not your internet connection).
2. Click **Fix**. The manager will ask for administrator permission (one UAC prompt), add the cockpit addresses (`10.24.6.1`, plus the older `192.168.100.1` so every generation of board can connect), and verify the change. Fix also permanently reserves both cockpit ranges for that adapter, which prevents the Hyper-V/virtual-adapter conflict described below. From Cockpit Manager 2.10.2, if the adapter also carries your internet, Fix keeps its automatic address (DHCP) on and adds the cockpit address beside your internet address; see [Internet and the cockpit on one Ethernet port](#internet-and-the-cockpit-on-one-ethernet-port).
3. The alert disappears and the status updates to **Listening**.

That's it. The fix persists across reboots; you won't need to do this again unless Windows resets the adapter (sometimes happens after a major Windows update or driver reinstall. The manager will alert you again if it does).

### Undo network changes

> [!NOTE]
> Requires Cockpit Manager **2.10.2** or later.

**UNDO NETWORK CHANGES**, in **Settings > Hardware > AIM Network**, takes the cockpit addresses (`10.24.6.1` and `192.168.100.1`) off every network port and removes the cockpit route reservation. A port left with no address of its own gets its automatic address (DHCP) turned back on. A port with a fixed address you set yourself keeps it. You'll get a Windows admin prompt.

Use it if setting up the AIM network cut off your internet.

## Option B: Set it manually

Use this if the automatic fix didn't work, or if you prefer to set it yourself.

### If your adapter is on a static IP (no DHCP)

1. Press `Win + R`, type `ncpa.cpl`, and press Enter.
2. Right-click your **cockpit Ethernet adapter** → **Properties**.
3. Select **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**.
4. Click **Advanced…**
5. Under **IP addresses**, click **Add…**
6. Enter IP `10.24.6.1`, subnet mask `255.255.255.0` → **Add**.
7. Click **OK** through all three dialogs.

### If your adapter is set to DHCP

The Advanced → Add button is grayed out on DHCP adapters. Use the command line instead.

> [!WARNING]
> Don't use `New-NetIPAddress` on an adapter that gets its address from your router. Windows turns DHCP off on that adapter, and if it carries your internet, your internet stops.

1. Right-click Start → **Terminal (Admin)** or **Windows PowerShell (Admin)**.
2. Find your cockpit adapter name:

    ```powershell
    Get-NetAdapter | Where-Object Status -eq 'Up'
    ```

    Note the `Name` column. It's usually `Ethernet`, `Ethernet 2`, or similar. Don't pick your Wi-Fi adapter.

3. Let the adapter keep DHCP beside a fixed address, then add the cockpit address and the older cockpit address (replace `Ethernet` with your adapter's actual name). Unconfigured boards on earlier firmware first appear through the older one:

    ```powershell
    netsh interface ipv4 set interface "Ethernet" dhcpstaticipcoexistence=enabled
    netsh interface ipv4 add address "Ethernet" 10.24.6.1 255.255.255.0
    netsh interface ipv4 add address "Ethernet" 192.168.100.1 255.255.255.0
    ```

    If the first command fails, this Windows can't keep DHCP beside a fixed address. Use a second Ethernet port for the cockpit instead.

4. Confirm it took:

    ```powershell
    Get-NetIPAddress -InterfaceAlias "Ethernet" -AddressFamily IPv4 | Format-Table IPAddress, PrefixOrigin
    Get-NetIPInterface -InterfaceAlias "Ethernet" -AddressFamily IPv4 | Format-Table Dhcp
    ```

    The first list should show your router's address (**Dhcp**) **and** `10.24.6.1` (**Manual**). The second should say **Enabled**.

## Check it worked

Switch back to the manager. The Network page should show:

- Status: **Listening**
- No alert banner

Power on a board. Within a few seconds of it booting, a row should appear in the board list with a green or amber dot and the board's IP address. If you see it, you're done. Move on to [Add Your First Board](add-your-first-board.md).

If your internet stopped after the change, see [Undo network changes](#undo-network-changes).

## If boards still don't appear

Work through these checks in order:

**1. Link light on the switch port.** Look at the port your board is plugged into. There should be a green or amber LED. No light at all means a cable, PoE, or power issue. Swap the cable first.

**2. PoE standard.** Confirm your switch supports **IEEE 802.3at** (PoE+). Boards will not power up from an 802.3af (standard PoE) switch. Check your switch's specs.

**3. Right adapter.** The `10.24.6.1` address has to be on the adapter that's physically connected to the cockpit switch, not a virtual adapter or your Wi-Fi. Run `ipconfig` in a terminal and look for `10.24.6.1` under the correct adapter.

**4. Virtual adapters.** Hyper-V / WSL / VM virtual switches can land on `10.24.6.x` and hijack the cockpit subnet. See the next section.

**5. Windows Firewall.** If you dismissed the firewall prompt when the manager first launched, port 8888 inbound may be blocked. Check **Windows Defender Firewall → Allow an app through Windows Firewall** and make sure **Cockpit Manager** (**AIM Cockpit Manager** on installs older than 2.7.0) is checked for **Private networks**.

**6. Still nothing?** See [Troubleshooting](troubleshooting.md) for deeper steps.

## Internet and the cockpit on one Ethernet port

The recommended setup is two adapters: one for internet, one dedicated to the cockpit switch. If your PC has a single Ethernet port that must carry both, read this first.

From Cockpit Manager **2.10.2**, **Fix** keeps DHCP on for a port that carries your internet and adds `10.24.6.1` beside your internet address, so the port keeps its router address, gateway and DNS. It also leaves that port's Windows network category (Private or Public) as it is, because it is your home network. If Windows won't keep DHCP beside the cockpit address, Fix leaves the port as it was and says so: use a second port.

> [!WARNING]
> Before 2.10.2, **Fix** turned DHCP off on the port it set up. On a port that also carried your internet, the internet stopped. If that happened to you, update the manager and click **UNDO NETWORK CHANGES** in **Settings > Hardware > AIM Network**. Or set the adapter back to **Obtain an IP address automatically** in `ncpa.cpl`.

If you'd rather not share one port, or your internet still has trouble with both on it, two ways to solve it, best first:

1. **Add a second Ethernet port.** A USB Ethernet adapter (about $15) becomes the dedicated cockpit port, your motherboard port keeps the internet, and the two never interact. This is the setup everything else in this guide assumes.

2. **Move your router's network to `10.24.6.x`** (advanced, but proven by a cockpit builder). Everything, internet and boards, then shares one network:
   - Change the router's LAN range to `10.24.6.x`, and make sure the router itself is NOT at `10.24.6.1` (many default to `.1`; move it to something like `.254`).
   - Reserve `10.24.6.1` for your PC in the router's DHCP settings, so the PC always gets the address the boards call home to.
   - Keep the router's DHCP pool away from the board addresses: the manager assigns boards static addresses starting at `10.24.6.11` and counting up. A pool like `.200`-`.250` leaves plenty of room for phones and laptops while staying clear. (Your boards' assigned addresses are listed on the Network page.)
   - Plug the cockpit's PoE switch into the router. Boards, PC, and internet now share the network, and the manager's Fix banner should report everything healthy.

## Virtual adapters (Hyper-V, WSL, VMware, VirtualBox)

Hyper-V's **Default Switch** (and the WSL NAT) picks a random private subnet at every boot; VMware / VirtualBox host-only networks sit wherever you configured them. If one lands on `10.24.6.x`, two interfaces claim the cockpit subnet and Windows may route board traffic into the virtual switch, where it dead-ends. Because the Default Switch re-rolls per boot, the classic symptom is *"worked for weeks, broke after a reboot"* with a configuration that still looks correct.

From manager v1.5.0, the Network page warns you and names the offending adapter automatically, and the **Fix** button immunizes you: it installs a permanent route reservation for both cockpit ranges on your cockpit adapter at metric 1. Auto-created routes carry metric 256, so the reservation always outranks whatever a virtual switch grabs. If you've run Fix on v1.5.0 or newer, this conflict is already solved and you can stop reading. The manual fixes below are for older versions, or if you configured the IP by hand.

**Check which interface owns the cockpit subnet:**

```powershell
Get-NetRoute -DestinationPrefix 10.24.6.0/24 | Format-Table InterfaceAlias, RouteMetric
```

(Or just scan `ipconfig` for a `vEthernet` / `VMnet` adapter holding a `10.24.6.x` address.)

**Fixes, in order of preference:**

1. **Reserve the subnet for the cockpit NIC** (what Fix does on v1.4.0+; run it yourself on older versions). An explicit metric-1 route always beats the auto-created routes virtual adapters get. Admin PowerShell, replace `Ethernet` with your cockpit adapter's name:

    ```powershell
    New-NetRoute -DestinationPrefix "10.24.6.0/24" -InterfaceAlias "Ethernet" -RouteMetric 1
    ```

2. **Re-home the virtual network.** For switches you created yourself, rebuild the NAT on a range outside `10.24.6.0/24` (e.g. `192.168.200.0/24`). The auto-generated Default Switch can't be pinned. Use the metric fix for that one.

3. **Disable the vEthernet adapter** (`ncpa.cpl` → right-click → *Disable*) while using the cockpit, if you rarely need the hypervisor.

---

**Next:** [Add Your First Board](add-your-first-board.md)
