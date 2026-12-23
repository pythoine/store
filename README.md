<p align="center">
  <a href="https://github.com/pythoine/store">
    <img
      src="store_pythoine/assets/store-pythoine.png"
      alt="Store Pythoine"
      width="256"
    >
  </a>
</p>

# Store Pythoine

**Get Pythoinated!**

Store Pythoine is a lightweight extension for Suite Pythoine that provides application catalogue enrichment and repository-based version discovery. Built with Python, it brings application information and online version checks into Suite Pythoine without introducing a separate desktop interface.

Current release: **0.0.5**

Repository: <https://github.com/pythoine/store>

## What Store Pythoine is

Store Pythoine is designed for people who want to explore the Suite Pythoine application collection and discover newer application versions from one familiar interface.

It works as an optional headless backend. Suite Pythoine provides the visible Store interface, application pages, trusted application catalogue, installed-version information, and installation management.

Store Pythoine checks the repositories authorised by Suite Pythoine rather than maintaining a separate authoritative list of applications or versions.

<p align="center">
<img src="https://raw.githubusercontent.com/pythoine/pythoine.github.io/main/screenshots/store/front.png" alt="Store Front" width="400"/>
<img src="https://raw.githubusercontent.com/pythoine/pythoine.github.io/main/screenshots/store/page.png" alt="App Page" width="400"/>
</p>

## Highlights

- Integrated Store experience within Suite Pythoine.
- Application discovery based on Suite Pythoine's trusted catalogue.
- Version discovery directly from authorised GitHub repositories.
- Application identity checks against Suite Pythoine's trusted catalogue.
- Bounded, concurrent repository checks with independent failure handling.
- Local catalogue snapshots for offline browsing.
- Support for extended application descriptions, highlights, screenshots, and release information through the Store content catalogue.
- Direct links to application release pages.
- Lightweight Python backend with no third-party runtime dependencies or separate graphical interface.

## Application discovery

Store Pythoine receives a local list of trusted application identities and repository locations from Suite Pythoine.

When an online refresh is requested, Store Pythoine reads the `suite-pythoine-component.json` file from each authorised repository. Application versions are declared by the applications themselves rather than by a central Store version list.

Repository checks run concurrently. An unavailable or unsuccessful repository check does not prevent information from other applications from being refreshed. Previously known version information can be retained with its failed-check status.

The declared repository version is not necessarily a published downloadable release. Release links allow users to visit the corresponding GitHub release pages.

## Offline browsing

Store Pythoine publishes a local `store-content.json` snapshot for Suite Pythoine to consume. This snapshot contains version information and can also carry richer catalogue content such as descriptions, highlights, screenshots, and release notes.

Normal Store browsing remains offline. Network access is used when an explicit online refresh or a supported download operation is requested.

## Running from source

Store Pythoine uses the common source-portable layout:

```text
main.py
suite-pythoine-component.json
store_pythoine/
```

Store Pythoine is intended to be installed and used through Suite Pythoine. It does not open a standalone application window.

From the extracted source root, the backend version and available commands can be inspected with:

```bash
python3 main.py --version
python3 main.py --help
```

No third-party Python runtime dependencies are required.

## Scope

Store Pythoine is an **optional Suite Pythoine extension** dedicated to catalogue enrichment and trusted-repository version discovery.

It does not independently discover arbitrary GitHub repositories, maintain its own authoritative application registry, or manage locally installed applications. Suite Pythoine remains responsible for application identity, installation state, and managed installation.

## Links

- Store Pythoine: <https://github.com/pythoine/store>
- Issues: <https://github.com/pythoine/store/issues>
- Suite Pythoine: <https://github.com/pythoine/suite>
- Publisher: <https://github.com/brunonlinespace>

Copyright © 2026 Bruno Machado.
