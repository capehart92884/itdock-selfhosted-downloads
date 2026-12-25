# ITDock Self-Hosted

ITDock is an IT documentation platform for managed service providers (MSPs) and internal IT teams. It brings client records, credentials, assets, and network diagrams into a searchable workspace, so technicians can find the information they need during onboarding, support, and handoffs.

[Download the latest stable release](https://github.com/capehart92884/itdock-selfhosted-downloads/releases/latest) · [Explore ITDock Self-Hosted](https://itdock.io/self-hosted) · [Quick Start](#quick-start)

## What you can do with ITDock

- **Keep IT documentation organized.** Store procedures, contacts, locations, and device records in dedicated workspaces.
- **Manage credentials securely.** Store credentials in an encrypted vault and control access with role-based permissions.
- **Track assets and document networks.** Keep inventory and network diagrams alongside the records technicians use to troubleshoot and plan changes.
- **Support team handoffs.** Give technicians a shared, searchable reference for client environments and recurring work.

## Self-hosted deployment

Run ITDock on your own Ubuntu or Debian server using Docker Compose. The official installer bundle pins the application image to the digest validated for that release. Your team operates the server and manages access, backups, updates, and recovery.

## Quick Start

1. Open the [latest stable release](https://github.com/capehart92884/itdock-selfhosted-downloads/releases/latest) and download the installer archive and its matching SHA256 checksum from **Assets**.
2. Verify the archive against the published checksum before extracting it. In the extracted directory, run `sha256sum -c SHA256SUMS` to verify the bundled files.
3. Read `README-INSTALL.txt` and run `sudo bash ./install.sh --help` to review the installation and networking options. Follow the instructions for your deployment mode, then complete first-run setup in your browser.
4. Use [Self-Hosted Customer Portal and license management](https://itdock.io/self-hosted/manage) for licensing help. For an existing installation, follow the upgrade instructions included in the release bundle.

## Official resources

- [ITDock website](https://itdock.io)
- [ITDock Self-Hosted product page](https://itdock.io/self-hosted)
- [ITDock Help Center and product documentation](https://itdock.io/help)
- [Self-Hosted Customer Portal and license management](https://itdock.io/self-hosted/manage)
- [Latest stable release and checksums](https://github.com/capehart92884/itdock-selfhosted-downloads/releases/latest)

## About this repository

This is the official public distribution repository for ITDock Self-Hosted installers, checksums, and release notes. ITDock Self-Hosted is proprietary software. The application source is private.
