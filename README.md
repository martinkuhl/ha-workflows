# Home Assistant Community Add-on: GitHub Action Workflows

[![License][license-shield]](LICENSE.md)
[![GitHub Actions][github-actions-shield]][github-actions]
![Project Maintenance][maintenance-shield]

GitHub Actions Workflows for the Home Assistant Community Add-ons

## About

This repository contains GitHub Actions Workflows that are shared across
the other Home Assistant Community Add-ons repositories.

It allows us to maintain all our workflows in a single place and reuse
them across the Home Assistant Community Add-ons organization.

While these workflows are public, they are subjected to change and not
versioned in terms of releases. Using them from this repository directly for
other project is possible, but not recommended for that reason.

## Differences from upstream

This is a fork of [hassio-addons/workflows][upstream], kept in sync by
merging its `main` branch. It differs in one place only:

- `app-deploy.yaml` and `addon-deploy.yaml` take a `publish` input that is
  `false` by default, and `DISPATCH_TOKEN` is optional. With `publish` off,
  a deploy builds and pushes the images but does not notify the app
  repositories (`repository`, `repository-beta`, `repository-edge`).

## License

MIT License

Copyright (c) 2021-2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

[github-actions-shield]: https://github.com/martinkuhl/ha-workflows/actions/workflows/workflows-ci.yaml/badge.svg
[github-actions]: https://github.com/martinkuhl/ha-workflows/actions/workflows/workflows-ci.yaml
[license-shield]: https://img.shields.io/github/license/martinkuhl/ha-workflows.svg
[maintenance-shield]: https://img.shields.io/maintenance/yes/2026.svg
[upstream]: https://github.com/hassio-addons/workflows
