#!/usr/bin/env python3
"""
majihack - Educational Network Scanner
For learning purposes only. Use responsibly.
"""

import socket
import sys
import datetime
from concurrent.futures import ThreadPoolExecutor

# Colors for output
GREEN = '\033[92m'
RED = '\033[91m'
YELLOW = '\033[93m'
BLUE = '\033[94m'
RESET = '\033[0m'
BOLD = '\033[1m'

def print_banner():
    print(f"""
{BOLD}{BLUE}╔═══════════════════════════════════════╗
║     majihack - Network Scanner       ║
║     Educational Tool v1.0            ║
╚═══════════════════════════════════════╝{RESET}
    """)

def scan_port(target, port, timeout=1):
    """Scan a single port"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        result = sock.connect_ex((target, port))
        sock.close()
        return result == 0
    except:
        return False

def get_service_name(port):
    """Get common service names for ports"""
    services = {
        20: 'FTP Data', 21: 'FTP', 22: 'SSH', 23: 'Telnet',
        25: 'SMTP', 53: 'DNS', 80: 'HTTP', 110: 'POP3',
        143: 'IMAP', 443: 'HTTPS', 465: 'SMTPS', 587: 'SMTP/TLS',
        993: 'IMAPS', 995: 'POP3S', 3306: 'MySQL', 3389: 'RDP',
        5432: 'PostgreSQL', 5900: 'VNC', 8080: 'HTTP Proxy'
    }
    return services.get(port, 'Unknown')

def scan_target(target, ports, threads=50):
    """Scan target for open ports"""
    print(f"\n{BOLD}[*] Scanning target: {target}{RESET}")
    print(f"[*] Time: {datetime.datetime.now()}")
    print("-" * 50)
    
    open_ports = []
    
    with ThreadPoolExecutor(max_workers=threads) as executor:
        results = list(executor.map(
            lambda p: (p, scan_port(target, p)),
            ports
        ))
    
    for port, is_open in results:
        if is_open:
            service = get_service_name(port)
            print(f"{GREEN}[+] Port {port}/tcp - OPEN - {service}{RESET}")
            open_ports.append(port)
    
    if not open_ports:
        print(f"{YELLOW}[-] No open ports found{RESET}")
    
    print("-" * 50)
    print(f"[*] Scan complete. Found {len(open_ports)} open ports.")
    return open_ports

def main():
    print_banner()
    
    print(f"{BOLD}Usage examples:{RESET}")
    print("  1. Single port:   python majihack.py -t 192.168.1.1 -p 80")
    print("  2. Port range:    python majihack.py -t 192.168.1.1 -r 1-100")
    print("  3. Common ports:  python majihack.py -t 192.168.1.1")
    
    if len(sys.argv) < 3:
        print(f"\n{RED}[!] Error: Missing arguments{RESET}")
        sys.exit(1)
    
    target = None
    ports = []
    
    for i in range(1, len(sys.argv)):
        if sys.argv[i] == '-t' or sys.argv[i] == '--target':
            target = sys.argv[i + 1]
        elif sys.argv[i] == '-p' or sys.argv[i] == '--port':
            ports = [int(sys.argv[i + 1])]
        elif sys.argv[i] == '-r' or sys.argv[i] == '--range':
            port_range = sys.argv[i + 1].split('-')
            ports = list(range(int(port_range[0]), int(port_range[1]) + 1))
    
    if not target:
        print(f"{RED}[!] Error: No target specified{RESET}")
        sys.exit(1)
    
    if not ports:
        # Default common ports
        ports = [21, 22, 23, 25, 53, 80, 110, 143, 443, 3306, 3389, 5432, 8080]
    
    try:
        target_ip = socket.gethostbyname(target)
        print(f"{BLUE}[*] Resolved {target} to {target_ip}{RESET}")
        scan_target(target_ip, ports)
    except socket.gaierror:
        print(f"{RED}[!] Error: Could not resolve hostname{RESET}")
    except KeyboardInterrupt:
        print(f"\n{YELLOW}[!] Scan cancelled by user{RESET}")

if __name__ == "__main__":
    main()
