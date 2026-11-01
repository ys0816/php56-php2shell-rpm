# PHP 5.6.40 RPM Build Guide

## 1. Overview

This document describes the procedure for building PHP 5.6.40 RPM packages with the PHP2Shell security patches for CVE-2026-109618 and CVE-2026-109619 on RHEL/CentOS 6 (EL6).

The build is based on Remi Collet's PHP 5.6 security backports, with an additional security patch from Anton Barinov.

## 2. Build Environment

| Item | Version / Description |
|---|---|
| OS | CentOS 6.5 x86_64 |
| PHP | 5.6.40 |
| RPM Release | 23.el6.remi |
| GCC | 4.4.7 |
| RPM Build Tools | rpmbuild |

## 3. Source Code and Patch

The following source code and patch are used.

| File | Description | Source |
|---|---|---|
| `php-src-security-backports.tar.gz` | PHP 5.6 security backports | [Remi Collet / php-src-security](https://github.com/remicollet/php-src-security/tree/PHP-5.6-security-backports) |
| `php-5.6-enhanced-remicollet.patch` | PHP2Shell security patch for Remi's source tree | [Anton Barinov / php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches/blob/main/patches/php-5.6-enhanced-remicollet.patch) |

The security patch is automatically applied by rpmbuild during the `%prep` stage, as defined in the SPEC file.

## 4. SPEC File

The SPEC file is based on php-5.6.40-41.remi.src.rpm from the Remi repository.

The following modifications are made for the EL6 build:

- Set the RPM release to `23.el6.remi`.
- Use php-src-security-backports.tar.gz as the source archive.
- Remove the original patch definitions and their application directives that are not used with the security backports source tree.
- Add the Anton Barinov security patch as `Patch1` and apply it during the `%prep` stage.
- Adjust the ICU-related conditions for EL6.
- Apply the recode/IMAP configuration workaround.
- Adjust the embedded PHP library installation path and SONAME.

The SPEC file is located at:

```text
SPECS/php56.spec
```

## 5. Build Dependencies

Install the packages required by the `BuildRequires` entries in the SPEC file.

The build dependencies are collected from the following repositories:

- [CentOS 6.5 Vault](https://vault.centos.org/6.5/os/x86_64/Packages/)
- [EPEL 6 Archive](https://archives.fedoraproject.org/pub/archive/epel/6/x86_64/Packages/)
- [EL6 Packages](https://pkgs.sysadmins.ws/el6/base/x86_64/)

Some dependencies require EL6-specific adjustments. In particular, `httpd-filesystem`, `nginx-filesystem`, `systemd-devel`, and `systemd-units` are not required for EL6.

To check the dependencies of an RPM package:

```bash
rpm -qpR package.rpm
```

## 6. Building the RPM Packages

Prepare the RPM build directories:

```bash
mkdir -p ~/rpmbuild/{BUILD,BUILDROOT,RPMS,SOURCES,SPECS,SRPMS}
```

Copy the source archive, security patch, and required configuration files into the appropriate directories:

- `SOURCES/`: Source archive, security patch, and configuration files
- `SPECS/`: SPEC file

Prepare the source code and automatically apply the security patch without compiling:

```bash
rpmbuild -bp ~/rpmbuild/SPECS/php56.spec
```

Build the binary RPM and source RPM packages:

```bash
rpmbuild -ba ~/rpmbuild/SPECS/php56.spec
```

The generated packages are placed under:

- `~/rpmbuild/RPMS/x86_64/`
- `~/rpmbuild/SRPMS/`

## 7. Package Verification

Check the generated RPM package information:

```bash
rpm -qpi ~/rpmbuild/RPMS/x86_64/*.rpm
```

Verify the SHA-256 checksums of the files distributed in this repository:

```bash
sha256sum -c SHA256SUMS
```

## 8. Repository Contents

| Directory / File | Description |
|---|---|
| `RPMS/x86_64/` | Built binary RPM packages |
| `SOURCES/` | Source files, configuration files, and security patches |
| `SPECS/` | RPM SPEC file |
| `SRPMS/` | Source RPM package |
| `SHA256SUMS` | SHA-256 checksums of distributed files |

## 9. References

- [Remi Collet - PHP 5.6 Security Backports](https://github.com/remicollet/php-src-security/tree/PHP-5.6-security-backports)
- [Anton Barinov - PHP2Shell Patches](https://github.com/Anton-Barinov/php2shell-patches)
- [Remi Repository - EL6 PHP 5.6 Archive](https://rpms.remirepo.net/archives/enterprise/6/php56/x86_64/)
