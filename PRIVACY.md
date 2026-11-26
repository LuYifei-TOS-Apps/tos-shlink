# Shlink on TOS privacy policy

This policy covers the self-hosted TOS package for Shlink. The NAS administrator operates the installation and controls its data and backups.

## Data and purpose

Shlink stores destination URLs, short codes, API key records and visit statistics in the Docker data volume mounted at `/etc/shlink/data`. Visit information can include source addresses and browser or referrer information, subject to Shlink settings.

## Sharing and external services

Opening a short link redirects the visitor's browser to the configured destination. Shlink can use a GeoLite2 database for visit geolocation if the operator configures it. The package supplies no GeoLite2 license key. The redirect destination and any geolocation or proxy services selected by the operator have their own data practices.

Installation and updates can contact TOS distribution services and container registries to obtain packages and images. Requests to external services are handled according to the services and locations selected by the operator.

## Retention, access, correction and deletion

Short links and visit records persist under the deployed settings. Use an authorized API client to query, edit or delete short links, and use Shlink's supported visit removal commands for visit history. The administrator manages data volume and backup retention.

To remove an entire instance, stop it and identify the app-owned storage in Docker Manager before deleting it. The NAS administrator should handle retained backups separately and verify the effects of the TOS uninstall options. Contact the NAS administrator to request access, correction or deletion of data held by the instance.

## Security and support

Keep API keys private and apply TLS when serving links beyond a trusted network. Restrict access to the SQLite data volume and backups.

For questions about the TOS package, use the repository's issue tracker. Omit private data, credentials and unredacted logs from public reports.
