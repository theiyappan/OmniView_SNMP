# OmniView SNMP

A lightweight desktop SNMP browser written in Java Swing. Point it at a device, choose an operation, and browse the results as an OID tree without loading any MIB files.

## Features

- **SNMP v1, v2c and v3**, using SNMP4J.
- **Five operations:** `WALK`, `GET`, `GET_NEXT`, `GET_BULK` and `SET`.
- **SNMPv3 security levels:** noAuthNoPriv, authNoPriv (MD5) and authPriv (MD5 with DES).
- **No MIB files needed.** A built-in dictionary names common OIDs such as `system`, `interfaces` and `hrStorage`.
- **Readable values.** Hex-encoded octet strings are converted to text when they are mostly printable.
- **Responsive UI.** Requests run in a background `SwingWorker`, and a walk can be stopped at any time. Walks are capped at 5,000 rows.

## Requirements

- JDK 17 or later
- An SNMP agent to query, such as [Net-SNMP](http://www.net-snmp.org/)

## Build and run

SNMP4J is included in `lib/`, so a JDK is all you need.

**Linux / macOS**

```sh
git clone https://github.com/theiyappan/OmniView_SNMP.git
cd OmniView_SNMP
javac -cp lib/snmp4j-3.8.2.jar -d out $(find src -name "*.java")
jar cfm OmniView.jar manifest.txt -C out .
java -jar OmniView.jar
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/theiyappan/OmniView_SNMP.git
cd OmniView_SNMP
javac -cp lib/snmp4j-3.8.2.jar -d out (Get-ChildItem src -Recurse -Filter *.java).FullName
jar cfm OmniView.jar manifest.txt -C out .
java -jar OmniView.jar
```

Keep `OmniView.jar` next to the `lib` folder, because it loads SNMP4J from there.

## Usage

1. Enter the agent's address as `host` or `host:port`. The port defaults to 161.
2. Choose the SNMP version. For v3, click **v3 Auth** and enter the username and passwords.
3. Enter a starting OID, such as `1.3.6.1.2.1.1` for system information.
4. Choose an operation and click **Go**. For `SET`, fill in **Val** first.

## Project structure

```text
src/main/java/com/omniview/
├── Main.java                     Application entry point
├── model/SnmpResult.java         One OID, value and type
├── service/ScanWorker.java       SNMP requests, run in the background
├── ui/
│   ├── MainFrame.java            Main window and controls
│   ├── TreeHelper.java           Builds the OID tree
│   └── SnmpTreeCellRenderer.java Tree styling
└── utils/
    ├── OidDictionary.java        Names for common OIDs
    └── SmartFormatter.java       Hex to text conversion
```

## Known limitations

- SNMPv3 uses a fixed authoritative engine ID. Set `ENGINE_ID_HEX` in `ScanWorker.java` to your agent's engine ID and rebuild.
- v1 and v2c requests always use the `public` community string.
- MD5 and DES are legacy algorithms. Use this tool on trusted or test networks.
