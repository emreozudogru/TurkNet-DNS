# TurkNet-DNS

TurkNet-DNS is a BIND (`named`) DNS configuration repository that keeps core DNS config fragments and zone lists together.

## Repository Structure

- `centos/named.conf`: Example `named.conf` for CentOS/RHEL-based systems.
- `common/master_zones`: Master zone definitions.
- `common/slave_zones`: Slave zone definitions.
- `common/reverse_zones`: Reverse DNS zone definitions.
- `common/*.yasakli.domain` and `common/*.nzf`: Domain lists and generated artifacts.

## Requirements

- BIND 9 (`named`)
- Linux (preferably CentOS/RHEL-compatible)
- Root/sudo privileges for DNS service management

## Quick Start

> These are example steps. Validate all changes in a staging environment before production deployment.

1. Clone the repository:

   ```bash
   git clone <repo-url>
   cd TurkNet-DNS
   ```

2. Copy configuration files to your target paths:

   ```bash
   sudo cp centos/named.conf /etc/named.conf
   sudo cp common/master_zones /etc/named/
   sudo cp common/slave_zones /etc/named/
   sudo cp common/reverse_zones /etc/named/
   ```

3. Validate configuration syntax:

   ```bash
   sudo named-checkconf /etc/named.conf
   ```

4. Restart and verify the DNS service:

   ```bash
   sudo systemctl restart named
   sudo systemctl status named
   ```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
