# PERSCOM API Postman Collection

The official [Postman](https://www.postman.com) collection and OpenAPI definition for the [PERSCOM](https://perscom.io) API. Use it to explore the API, try requests against your own organization, and generate client code.

## Contents

| Path                                   | Description                                                              |
| -------------------------------------- | ------------------------------------------------------------------------ |
| `postman/collections/PERSCOM API.json` | The Postman collection (format v2.1), with a request for every endpoint  |
| `index.json`                           | The OpenAPI 3.0.3 definition the collection is generated from            |
| `.postman/`                            | Postman configuration that links this repository to the Postman API      |

## Getting Started

You need an active PERSCOM account at [https://perscom.io](https://perscom.io) and an API key. To create a key, open **Integrations** > **API Keys** in your PERSCOM dashboard. See [Authentication](https://docs.perscom.io/api-reference/authentication) for details.

### Fork the Collection

Click the button to fork the official PERSCOM API collection into your Postman workspace. Remember to pull upstream changes from time to time to get the latest updates.

<a href="https://app.getpostman.com/run-collection/7901103-9c9e8242-21b0-47ef-ba7b-7c712162c256?action=collection%2Ffork&source=rip_markdown&collection-url=entityId%3D7901103-9c9e8242-21b0-47ef-ba7b-7c712162c256%26entityType%3Dcollection%26workspaceId%3D1f6492d8-21a2-4e2f-b2a8-55c55f80e062" target="_blank">
  <img noZoom src="https://run.pstmn.io/button.svg"  alt="Run in Postman"/>
</a>

### Import From This Repository

Alternatively, clone this repository and import the files directly:

1. In Postman, select **Import**.
2. Choose `postman/collections/PERSCOM API.json` to import the collection, or `index.json` to import the OpenAPI definition and let Postman generate a collection from it.

## Usage

1. Open the collection's **Variables** tab and set:
   - `bearerToken`: your PERSCOM API key. The collection sends it as a Bearer token on every request.
   - `baseUrl`: defaults to `https://api.perscom.io`. Change it only if you are pointing at a different PERSCOM instance.
2. Choose a request. Each request has a `version` path variable, which defaults to `v2`.
3. Fill in any path, query, or body parameters and select **Send**.

Requests run against your live organization data, so be careful with requests that create, update, or delete records. Grant the API key only the scopes you need.

## Documentation

The full API reference is available at [https://docs.perscom.io/api-reference/introduction](https://docs.perscom.io/api-reference/introduction).

## Contributing

Please see [here](.github/CONTRIBUTING.md) for more details about contributing.

## License

The PERSCOM API Postman collection is open-source software licensed under the [MIT License](LICENSE.md).
