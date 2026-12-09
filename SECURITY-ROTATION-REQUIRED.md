# Credential rotation required

The source archive supplied for this project contained a populated `.env` file. The distributable project has had that file removed, and `.env` is excluded by `.gitignore`.

As a precaution, rotate every credential that was present in that uploaded file before deploying or continuing to use the service:

- TiDB/MySQL password (and revoke the previous credential)
- JWT signing secret (this invalidates all existing sessions)
- Cloudinary API secret
- Any bootstrap administrator passwords represented by the configured bcrypt hashes; create new hashes after changing those passwords

Do not paste the replacement values into source code or commit them. Add them through your hosting provider's secret/environment-variable settings. Keep a local `.env` file only on your own machine.
