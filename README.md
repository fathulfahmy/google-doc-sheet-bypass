# Google Doc Sheet Bypass

FastAPI web app that downloads public Google Docs and Sheets as Word and CSV files in a ZIP archive.

## Quick Start

```bash
docker compose up --build
```

Open `http://localhost:8000`, choose Docs to docx or Sheets to csv, enter the document ID, and click Download all.

## Features

- **Document and spreadsheet export** - Fetches public Google Docs and Sheets HTML and converts them into .docx and .csv files.
- **Multi-sheet support** - Discovers every sheet in a spreadsheet and packages all converted files into a single download.

## Communication

[GitHub Discussions](https://github.com/fathulfahmy/google-doc-sheet-bypass/discussions) and [LinkedIn](https://www.linkedin.com/in/fathulfahmy) are available.

## Contributing

Contributions Welcome! You can contribute in the following ways.

- Create an Issue - [Propose a new feature](https://github.com/fathulfahmy/google-doc-sheet-bypass/issues/new?template=feature-request.yml). [Report a bug](https://github.com/fathulfahmy/google-doc-sheet-bypass/issues/new?template=bug-report.yml).
- Share - Share your thoughts on blog, social media, and others.
- Sponsor - Support the maintainers through GitHub Sponsors: [@fathulfahmy](https://github.com/sponsors/fathulfahmy).

For more details, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributors

Thanks to [all contributors](https://github.com/fathulfahmy/google-doc-sheet-bypass/graphs/contributors)!

## Authors

[Fathul Fahmy](https://github.com/fathulfahmy)

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
