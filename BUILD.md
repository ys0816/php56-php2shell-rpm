# PHP 5.6.40 Security Backport RPM Build Guide

## 1. Overview

This document describes the procedure for building PHP 5.6.40 RPM packages for EL6 (RHEL/CentOS 6).

The build is based on Remi Collet's PHP 5.6 security backports, using the `PHP-5.6-security-backports-openssl11` branch.

The packages include security fixes intended to address the following vulnerabilities:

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

## 3. Source Code

The following source code is used for the build.

| File | Description | Source |
|---|---|---|
| `PHP-5.6-security-backports-openssl11.tar.gz` | PHP 5.6 security backports with OpenSSL 1.1 support | [Remi Collet / php-src-security](https://github.com/remicollet/php-src-security/tree/PHP-5.6-security-backports-openssl11) |

The source archive contains Remi Collet's PHP 5.6 security backports and the associated source code changes.

The archive's top-level directory is:

```text
php-src-security-PHP-5.6-security-backports-openssl11
```

The security fixes included in the selected source code are intended to address the vulnerabilities listed in Section 1.

No additional security patches from other projects are applied in this build.

## 4. SPEC File

The SPEC file is based on `php-5.6.40-41.remi.src.rpm` from the Remi repository.

The following modifications are made for the EL6 build:

- Set the RPM release to `23.el6.remi`.
- Use `PHP-5.6-security-backports-openssl11.tar.gz` as the source archive.
- Set the source directory to `php-src-security-PHP-5.6-security-backports-openssl11`.
- Remove the original patch definitions and their application directives that are not used with the security backports source tree.
- Adjust the ICU-related conditions for EL6.
- Apply the recode/IMAP configuration workaround.
- Adjust the embedded PHP library installation path and SONAME.

The original RPM Release number `23.el6.remi` is preserved to maintain version dependencies with related packages such as `php-common` and `php-cli`.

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

Copy the source archive and required configuration files into the appropriate directories:

- `SOURCES/`: Source archive and configuration files
- `SPECS/`: SPEC file

Prepare the source code without compiling:

```bash
rpmbuild -bp ~/rpmbuild/SPECS/php56.spec
```

This command extracts the source archive and executes the `%prep` section of the SPEC file.

The extracted source directory is:

```text
~/rpmbuild/BUILD/php-src-security-PHP-5.6-security-backports-openssl11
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
| `SOURCES/` | Source archive and configuration files |
| `SPECS/` | RPM SPEC file |
| `SRPMS/` | Source RPM package |
| `SHA256SUMS` | SHA-256 checksums of distributed files |

## 9. References

- [Remi Collet - PHP 5.6 Security Backports (OpenSSL 1.1 branch)](https://github.com/remicollet/php-src-security/tree/PHP-5.6-security-backports-openssl11)
- [Remi Repository - EL6 PHP 5.6 Archive](https://rpms.remirepo.net/archives/enterprise/6/php56/x86_64/)
