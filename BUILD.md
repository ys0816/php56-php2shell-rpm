# PHP 5.6.40 Security Backport RPM Build Guide

## 1. Overview

This document describes the procedure for building PHP 5.6.40 RPM packages with additional security patches for EL6 (RHEL/CentOS 6).

The build is based on Remi Collet's PHP 5.6 security backports, with additional security patches from Anton Barinov's `php2shell-patches` project.

The packages address the following vulnerabilities:

- CVE-2026-109618
- CVE-2026-109619
- CVE-2026-115560
- CVE-2026-126714
- CVE-2026-128064
- CVE-2026-129289
- CVE-2026-129496

## 2. Build Environment

| Item | Version / Description |
|---|---|
| OS | CentOS 6.5 x86_64 |
| PHP | 5.6.40 |
| RPM Release | 23.el6.remi |
| GCC | 4.4.7 |
| RPM Build Tools | rpmbuild |

## 3. Source Code and Patches

The following source code and patches are used.

| File | Description | Source |
|---|---|---|
| `php-src-security-backports.tar.gz` | PHP 5.6 security backports | [Remi Collet / php-src-security](https://github.com/remicollet/php-src-security/tree/PHP-5.6-security-backports) |
| `php-5.6-enhanced-remicollet.patch` | Enhanced security patch for Remi's source tree | [Anton Barinov / php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches/blob/main/patches/php-5.6-enhanced-remicollet.patch) |
| `cve-2026-126714-php5.patch` | Security patch for CVE-2026-126714 | [Anton Barinov / php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches/blob/main/patches/cve-2026-126714-php5.patch) |
| `cve-2026-128064-php5.patch` | Security patch for CVE-2026-128064 | [Anton Barinov / php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches/blob/main/patches/cve-2026-128064-php5.patch) |
| `cve-2026-129289-php5.patch` | Security patch for CVE-2026-129289 | [Anton Barinov / php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches/blob/main/patches/cve-2026-129289-php5.patch) |
| `cve-2026-129496-php5.patch` | Security patch for CVE-2026-129496 | [Anton Barinov / php2shell-patches](https://github.com/Anton-Barinov/php2shell-patches/blob/main/patches/cve-2026-129496-php5.patch) |

The patch-to-CVE mapping is as follows:

| Patch | CVE |
|---|---|
| `php-5.6-enhanced-remicollet.patch` (`Patch1`) | CVE-2026-109618, CVE-2026-109619, CVE-2026-115560 |
| `cve-2026-126714-php5.patch` (`Patch2`) | CVE-2026-126714 |
| `cve-2026-128064-php5.patch` (`Patch3`) | CVE-2026-128064 |
| `cve-2026-129289-php5.patch` (`Patch4`) | CVE-2026-129289 |
| `cve-2026-129496-php5.patch` (`Patch5`) | CVE-2026-129496 |

The patches are automatically applied by `rpmbuild` during the `%prep` stage, as defined in the SPEC file.

The patch application order is:

1. `php-5.6-enhanced-remicollet.patch` (`Patch1`)
2. `cve-2026-126714-php5.patch` (`Patch2`)
3. `cve-2026-128064-php5.patch` (`Patch3`)
4. `cve-2026-129289-php5.patch` (`Patch4`)
5. `cve-2026-129496-php5.patch` (`Patch5`)

## 4. SPEC File

The SPEC file is based on `php-5.6.40-41.remi.src.rpm` from the Remi repository.

The following modifications are made for the EL6 build:

- Set the RPM release to `23.el6.remi`.
- Use `php-src-security-backports.tar.gz` as the source archive.
- Remove the original patch definitions and their application directives that are not used with the security backports source tree.
- Add Anton Barinov's enhanced security patch as `Patch1`.
- Add the four individual CVE patches as `Patch2` through `Patch5`.
- Apply all five patches during the `%prep` stage.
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

To check the dependencies of an RPM package:

```bash
rpm -qpR package.rpm
```

## 6. Building the RPM Packages

Prepare the RPM build directories:

```bash
mkdir -p ~/rpmbuild/{BUILD,BUILDROOT,RPMS,SOURCES,SPECS,SRPMS}
```

Copy the source archive, security patches, and required configuration files into the appropriate directories:

- `SOURCES/`: Source archive, security patches, and configuration files
- `SPECS/`: SPEC file

Prepare the source code and automatically apply all security patches without compiling:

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

Verify the SHA-256 checksums of the RPM packages, source files, and SPEC files distributed in this repository.

Run the following command from the repository root directory:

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

- [Anton Barinov - PHP2Shell Patches](https://github.com/Anton-Barinov/php2shell-patches)
- [Remi Collet - PHP 5.6 Security Backports](https://github.com/remicollet/php-src-security/tree/PHP-5.6-security-backports)
- [Remi Repository - EL6 PHP 5.6 Archive](https://rpms.remirepo.net/archives/enterprise/6/php56/x86_64/)
