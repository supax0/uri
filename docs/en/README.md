<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# uri

**Parse, build and escape URIs**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Splits an address into its scheme, authority, path, query and fragment, puts one back together, and percent-encodes the text placed inside it.

## Features

- Query strings as name and value pairs, read and written
- Percent-encoding and strict decoding
- Conversion between file paths and `file://` addresses

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add uri
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `uri` | `عنوان_موحد` | Addresses, queries and percent-encoding |

## Notes

- In a query, `+` stays a plus sign. The form encoding that reads it as a space is in `http`.

## License

[MIT](../../LICENSE)
