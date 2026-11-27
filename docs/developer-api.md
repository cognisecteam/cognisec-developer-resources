# Developer API

The Cognisec API supports account-scoped integrations, including model catalogs, conversations, media uploads, account status, and transaction requests.

## Authentication

Use a scoped developer API key only from a trusted server. Do not place the key in browser code, mobile applications, public examples, or source control. A developer key is not a user login credential and cannot by itself authorize movement of assets.

## Transactions

The API may create a swap or withdrawal request for the account owner to review. The owner must approve the latest request details through Cognisec. Do not treat request creation as transaction execution.

## API contract

The service's OpenAPI document is the contract source. Keep client types synchronized with that contract and regenerate generated API bindings after contract changes.
