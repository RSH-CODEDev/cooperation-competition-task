# Two-computer lab setup

Computer **A** starts the coordinating server and runs one participant window. Computer **B** connects to A and runs the other window. Use Windows x64, one keyboard per player, and a wired Ethernet connection for the lab run.

## 1. Connect the computers and assign addresses

Connect the two computers to the same Ethernet switch, or connect their Ethernet adapters directly. If they use an existing lab network, use the IP addresses assigned by that network and confirm both devices can communicate. Use `ipconfig` to find the IPv4 address of the Ethernet adapter on each computer.

For a separate wired connection, use a subnet that is unused by either computer's other network connections. The following example uses a dedicated `192.168.50.0/24` subnet:

| Ethernet setting | Computer A | Computer B |
|---|---|---|
| IPv4 address | `192.168.50.10` | `192.168.50.11` |
| Subnet mask | `255.255.255.0` | `255.255.255.0` |
| Prefix length if Windows asks | `24` | `24` |
| Default gateway and DNS | Leave blank for the isolated link | Leave blank for the isolated link |

In Windows, open **Settings → Network & internet → Ethernet → IP assignment → Edit**. Select **Manual**, enable IPv4 and enter the values for that computer. If the screen asks for a subnet mask, use the mask from the table. On a managed network, use the addresses assigned by the lab. [Microsoft's IPv4 setup guide](https://support.microsoft.com/en-gb/windows/experience/connectivity-networking/essential-network-settings-and-tasks-in-windows)

## 2. Add each external configuration

Copy the [A lab example](../cooperation-competition-configs/lab-A.config.example.json) to computer A and the [B lab example](../cooperation-competition-configs/lab-B.config.example.json) to computer B. Name each file `config.json` and place it beside that computer's EXE. Both files must use **A's address** for `socketIO.host` and the same `socketIO.port`. In this example the port is `18765`.

Start with `triggers.enable: false` on both computers. This tests the network, task and Excel export without requiring a parallel port.

## 3. Allow the task through Windows Firewall

Keep Windows Firewall enabled. On **A**, open **Windows Defender Firewall with Advanced Security → Inbound Rules → New Rule**. Choose **Port**, select **TCP**, enter local port `18765` and allow the connection for the profile in use on the lab adapter. In the rule's **Scope** properties, restrict the remote IP to B's address.

Alternatively, on A run this in an administrator PowerShell window using the actual lab addresses:

```powershell
New-NetFirewallRule -Name "CooperationTaskLab18765" `
  -DisplayName "Cooperation Task from computer B" `
  -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18765 `
  -LocalAddress 192.168.50.10 -RemoteAddress 192.168.50.11
```

The same TCP port carries the task page and Socket.IO communication. A requires the inbound rule. B makes an outbound connection, which must be allowed by the lab's policy. Keep the port on the lab network and use a port that is free on A. [Windows Firewall rule documentation](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule)

## 4. Try a complete software-only run

1. Start **A**. Leave it on the opening screen.
2. On **B**, open PowerShell and run:

   ```powershell
   Test-NetConnection -ComputerName 192.168.50.10 -Port 18765
   ```

   Look for `TcpTestSucceeded : True`. This checks the same TCP endpoint the app will use. If it is false, check that A is running, both adapters are on the same subnet, the address and port in both config files match, and the firewall rule uses B's current address. [Microsoft network test reference](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
3. Start **B**. Press **↑** on one computer and check that it waits. Press **↑** on the other, then complete the task on both.
4. Open both Desktop reports. The bundled run has two trial rows and six questionnaire response rows in each role's workbook.

## Optional parallel-port triggers

Use a **native LPT parallel port** or a **PCI/PCIe parallel-port card that exposes a compatible hardware I/O port range** to Windows. The app writes event bytes through Highrez `InpOutx64` and needs a port it can address directly. A USB-to-parallel printer adapter is unsuitable for this bundled interface. The available card and its Windows driver must support the lab computer and expose an address accepted by the current build. [Highrez InpOut documentation](https://www.highrez.co.uk/downloads/inpout32/)

1. In **Device Manager**, locate the parallel-port device, open **Properties → Resources** and read the start of its **I/O Range**. Set `triggers.portAddress` to that value for each computer that sends triggers. See the [accepted addresses and pulse settings](../cooperation-competition-configs/README.md#parallel-port-triggers). An address outside that list requires a build that supports the card.
2. Use the recording equipment manufacturer's supported parallel trigger cable or interface. Verify the input pinout, electrical levels and isolation with the lab equipment documentation before connecting it. Ask the lab administrator to handle any driver installation or Windows driver policy.
3. Set `triggers.enable` to `true` where a trigger output is connected. Keep A's and B's code assignments distinct wherever the acquisition protocol needs to distinguish them.
4. Record a short test on the acquisition system. Check the idle byte, event codes, pulse width, and whether the recording system receives the expected markers for fixation, circle activation, selection, result and end. Use the acquisition recording to verify timing on the actual lab setup.
