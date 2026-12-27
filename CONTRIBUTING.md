# Contributing to kept

Thanks for helping. Every kept service is one small Go program, so most changes are quick to make and to review.

## Before you start

- **Bug?** Open an issue in that service's repo, with the request you sent and what came back.
- **New feature?** Open an issue first. kept rebuilds what the retired AWS service did, so the question is usually "did the original do this, and do people moving over need it?"

## Making a change

1. Fork the repo and clone it. You need Go 1.22 or newer. transcode also needs `ffmpeg` to run jobs.
2. Make the change. For a bug, add a test that fails without your fix.
3. Run what CI runs:

   ```sh
   gofmt -l .
   go vet ./...
   go test -race ./...
   ```

4. Update the README if behaviour changed, then open a pull request.

## House rules

- **Standard library only.** The services have no third-party dependencies, which keeps them easy to audit and to keep running for years.
- **Don't break saved data.** People upgrade in place, so new versions must read files written by old ones.
- **Every source file** starts with `SPDX-License-Identifier: AGPL-3.0-or-later`.

## Licence

By contributing, you agree that your work is licensed under AGPL-3.0-or-later, like the rest of kept.
