# Changelog

## Consolidated engineering pass

- Retained the existing RUIKS product structure, pages, assets, database schema and API surface.
- Prevented public self-registration for faculty, HOD and administrator roles; student and guest self-registration remain available.
- Added dedicated sign-in and registration rate limits.
- Replaced permissive cross-origin access with an explicit allowlist.
- Added trusted-proxy configuration for deployments behind a reverse proxy.
- Restricted upload MIME types and bounded multipart fields/parts.
- Returned a conflict response for duplicate phone/roll-number constraints.
- Added cache policies for static assets while keeping the HTML entry point non-cacheable.
- Added accessibility support for keyboard focus, skip navigation and reduced motion.
- Added local structural/syntax checks and refreshed setup, security and deployment documentation.
- Removed the supplied `.env` file from the distributable and added a credential-rotation notice.

## Verification boundary

Local project checks pass. Live database, Cloudinary, hosting, SMS/OTP, load and external dependency-audit checks were not possible without the relevant service access/network. See `README.md` and `SECURITY-ROTATION-REQUIRED.md`.
