# PHP 5.6.40 Security Backport RPM

## Overview

This repository contains PHP 5.6.40 RPM packages rebuilt from Remi Collet's PHP 5.6 security backports for EL6.

The packages include security fixes intended to address the following vulnerabilities:

- CVE-2026-109618
- CVE-2026-109619
- CVE-2026-115560
- CVE-2026-126714
- CVE-2026-128064
- CVE-2026-129289
- CVE-2026-129496

## Changes

- Based on Remi Collet's `PHP-5.6-security-backports-openssl11` branch.
- Built PHP using the security fixes included in the selected source code.
- Modified the SPEC file for EL6 compatibility.
- Preserved the original RPM Release number: `23.el6.remi`.

The original Release number was retained to maintain version dependencies with related packages such as `php-common` and `php-cli`.

## RPM Information

| Item | Value |
|---|---|
| PHP Version | 5.6.40 |
| Target Environment | EL6 x86_64 |
| RPM Release | 23.el6.remi |
| Architecture | x86_64 |

## Installation

If PHP `5.6.40-23.el6.remi` is already installed, use either of the following commands to reinstall the package using the RPM provided in this repository.

Using `yum`:

```bash
yum reinstall --disablerepo='*' php-5.6.40-23.el6.remi.x86_64.rpm
```

Or using `rpm`:

```bash
rpm -Uvh --replacepkgs php-5.6.40-23.el6.remi.x86_64.rpm
```

The `yum` command displays a transaction summary and prompts for confirmation before proceeding. Enter `y` to continue or `N` to cancel.

The `rpm` command performs the reinstall without an interactive confirmation prompt. To test the transaction without installing the package, run:

```bash
rpm -Uvh --replacepkgs --test php-5.6.40-23.el6.remi.x86_64.rpm
```

Run the installation command from the directory containing the RPM file.

## Repository Structure

- `RPMS/x86_64/` - Built binary RPM packages
- `SOURCES/` - PHP source archive and configuration files
- `SPECS/` - RPM SPEC file
- `SRPMS/` - Source RPM package
- `BUILD.md` - Build instructions
- `SHA256SUMS` - SHA-256 checksums of the included files

## References

- Remi Collet's PHP 5.6 Security Backports (OpenSSL 1.1 branch)  
  https://github.com/remicollet/php-src-security/tree/PHP-5.6-security-backports-openssl11

- Remi RPM Archive (EL6 PHP 5.6)  
  https://rpms.remirepo.net/archives/enterprise/6/php56/x86_64/

## Disclaimer

This repository is intended for maintaining existing environments running PHP 5.6.40.

PHP 5.6 and RHEL/CentOS 6 are legacy versions. Additional security measures are required for the entire operating environment, including the operating system and PHP runtime.

The security fixes included in the upstream source code are intended to address the vulnerabilities listed above. However, this does not guarantee protection against other known or unknown vulnerabilities.

These security fixes are community-maintained backports and are not official PHP Group security releases.
