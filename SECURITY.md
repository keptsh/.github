# Security

## Reporting a problem

Please don't put the details of a security problem in a public issue.

Open the **Security** tab of the repo it affects and choose **Report a vulnerability**. If that button isn't there, open an issue that says only that you have a security report, and a maintainer will arrange a private way to send it.

Include the service, its version (from `/healthz`), and the steps to reproduce the problem.

## Supported versions

Fixes go into the latest version of each service.

## Running kept safely

- Set `KEPT_API_KEY` before anything outside your machine can reach the port. Without it, anyone who can connect has full control.
- Put a TLS proxy in front if you use kept over a network, so the key isn't sent in the clear.
- Treat button press links as secrets. Anyone who has one can press the button. If one leaks, replace it.
