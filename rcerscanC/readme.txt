# RCER Shell (v4.0)

**RCER** is an interactive command-line utility for comprehensive network diagnostics, local security auditing, and system resource monitoring. It features an animated ASCII interface and runs on **KrNLRCER Core (v4.0)**.

![RCER Shell Preview](screenshot.png)
*(Replace `screenshot.png` with the actual path to your screenshot)*

---

## Key Features

* **System Monitoring:** Quick overview of CPU load, RAM usage, and system uptime.
* **Network Diagnostics:** Ping checks, route tracing, DNS lookups, SSL certificate inspection, and HTTP header analysis.
* **Local Security Audit:** Port scanning on `localhost` and monitoring of active network connections.
* **Reporting:** Export collected system and diagnostic data to a plain text file.

---

## Command Reference

Type `rcer help` inside the shell to display the list of available commands.

### System and Utilities

| Command | Description |
| :--- | :--- |
| `rcer sysinfo` | Displays system summary including CPU load, RAM usage, and uptime. |
| `rcer report` | Saves a detailed system report to a text file. |
| `rcer clear` | Clears the terminal and restarts the startup banner animation. |
| `rcer exit` | Terminates the session and exits the program. |

### Network and IP

| Command | Description |
| :--- | :--- |
| `rcer myip` | Shows local and external IP addresses, ISP details, and geolocation. |
| `rcer interfaces` | Lists all network adapters along with their IP and MAC addresses. |
| `rcer speed` | Measures current internet connection speed. |
| `rcer netstat` | Displays active network connections on your PC. |
| `rcer scanlocal` | Performs an open port audit on your local machine (`localhost`). |

### Host and Web Diagnostics

| Command | Description |
| :--- | :--- |
| `rcer ping <host>` | Checks host availability by sending 4 packets. |
| `rcer trace <host>` | Traces the network route to the specified host. |
| `rcer dns <domain>` | Resolves IP addresses for a given domain name (DNS lookup). |
| `rcer ssl <domain>` | Inspects the SSL certificate status and details of a website. |
| `rcer headers <url>` | Retrieves and displays HTTP response headers from a server. |

---

## Installation and Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd rcer-shell
   ```

2. **Run the application:**
   *(Adjust the commands below based on your tech stack)*
   ```bash
   # If built with Python:
   pip install -r requirements.txt
   python main.py

   # If running a compiled executable (Windows):
   rcer.exe
   ```

---

## Usage Examples

```text
RCER > rcer myip
RCER > rcer ping google.com
RCER > rcer ssl github.com
RCER > rcer scanlocal
```

---

## Disclaimer

This utility is intended strictly for personal system administration, educational purposes, and authorized network diagnostics. The author is not responsible for any misuse of this software.

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.
