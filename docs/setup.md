# Setup and operation

Set variables in the environment or in a `.env` file in the working directory, then restart otpravkarr.

## Master key

Generate a key once, with `openssl rand -base64 32`. Set it in one of these, never both:

| Variable | Holds |
| --- | --- |
| `OTPRAVKARR_SECRET_KEY` | the key itself |
| `OTPRAVKARR_SECRET_KEY_FILE` | the path of a file with the key, such as a Docker secret |

> [!WARNING]
> On an existing install, never generate a new key to get past an error. otpravkarr would start, but it could no longer read the secrets it has stored.

If the key is missing or refused, set it again exactly as you saved it. Look for a variable lost in an upgrade, a stray space, a missing character or quotes that became part of the key.

If you changed the key by mistake, set the old one back. If you must change it, enter every stored secret again afterwards.

## Database

Give the database a folder of its own, on a persistent volume. The database is `data/otpravkarr.db` in the working directory, unless `OTPRAVKARR_DATABASE_PATH` names another file.

To back up, stop otpravkarr and copy the whole folder. The `.db` file alone is not a backup: recent data, even the owner account, can be in the files beside it. Keep a copy of the master key too, but not in the same place.

To restore, stop otpravkarr, replace the whole folder with the copy, and use the same master key.

Back up before each upgrade, and note the commit you run (`git rev-parse HEAD`). An older version won't start on a database that a newer one has updated. To go back, check out that commit, run `bun ci`, build it and restore its backup.

## Reverse proxy

Pass the browser's `Host` header on to otpravkarr. In nginx, use `proxy_set_header Host $http_host;`. If the proxy must change `Host`, set `ORIGIN` instead:

| Variable | Holds | Default |
| --- | --- | --- |
| `ORIGIN` | the address browsers use, such as `https://otpravkarr.example`, without a path; leave it out rather than empty | none |

If you see "Access denied" when you submit a form, check `ORIGIN`. If it is set, it must match the address in the browser exactly. If it isn't set, the proxy is changing the `Host` header.

> [!WARNING]
> Over HTTPS, otpravkarr tells browsers to use only HTTPS for its host name for a year, on every port. Other apps on the same host name then need HTTPS too.

## Server

Change these only if the defaults don't suit you:

| Variable | Holds | Default |
| --- | --- | --- |
| `HOST` | the address to listen on | all interfaces |
| `PORT` | the port to listen on | `3000` |
| `SHUTDOWN_TIMEOUT` | seconds that open requests get to finish when stopping | `30` |
| `CONNECTION_IDLE_TIMEOUT` | seconds before an idle connection closes, at most 255; `0` turns it off | `10` |
| `BODY_SIZE_LIMIT` | the largest request body | `512K` |

In a container, allow more than 5 seconds on top of `SHUTDOWN_TIMEOUT` for stopping. With the default, set `stop_grace_period: 40s` in Compose. Docker's own 10 seconds can end otpravkarr before it closes the database.

For health checks, use `/healthz`.

## Logs

Read the logs from standard output, one JSON entry per line. Set `OTPRAVKARR_LOG_DEBUG=true` for more detail.

Passwords, tokens and keys are removed from log entries. The setup token is printed beside them in plain text, so keep the output private: until you create the owner account, whoever reads a valid token can take over otpravkarr.
