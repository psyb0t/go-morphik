# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.4.0, 2027-01-01

- Breaking: removed the operations that Morphik's API spec no longer lists. Each had a `Client` method, a `ClientWithResponses` `...WithResponse` method, a `New...Request` builder, a `Parse...Response` function, the `Params`, body and `Response` types, and the `ClientInterface` and `ClientWithResponsesInterface` entries.
- Removed the connector operations `InitiateAuthEeConnectorsInitiateAuthPost`, `FinalizeAuthEeConnectorsFinalizeAuthPost`, `DisconnectEeConnectorsDisconnectPost`, `GetStatusEeConnectorsStatusPost`, `ListFilesEeConnectorsListFilesPost`, `GetInitiateAuthUrlEeConnectorsConnectorTypeAuthInitiateUrlGet`, `GetAuthStatusForConnectorEeConnectorsConnectorTypeAuthStatusGet`, `FinalizeManualAuthEeConnectorsConnectorTypeAuthFinalizePost`, `ConnectorOauthCallbackEeConnectorsConnectorTypeOauth2callbackGet`, `ListFilesForConnectorEeConnectorsConnectorTypeFilesGet`, `IngestFileEeConnectorsConnectorTypeIngestPost` and `IngestRepositoryEeConnectorsConnectorTypeIngestRepositoryPost`.
- Removed the V2 operations `IngestDocumentV2V2DocumentsPost`, `DeleteDocumentV2V2DocumentsDocumentIdDelete` and `RetrieveChunksV2V2RetrieveChunksPost`.
- Removed the summary operations `GetDocumentSummaryDocumentsDocumentIdSummaryGet`, `UpsertDocumentSummaryDocumentsDocumentIdSummaryPut`, `GetFolderSummaryFoldersFolderIdOrNameSummaryGet` and `UpsertFolderSummaryFoldersFolderIdOrNameSummaryPut`, and the folder operation `MoveFolderFoldersFolderIdOrNameMovePost`.
- Removed the types those operations used: `BodyIngestDocumentV2V2DocumentsPost`, `ConnectorAuthRequest`, `ConnectorAuthResponse`, `ConnectorAuthStatus`, `ConnectorFile`, `ConnectorIngestRequest`, `ConnectorListFilesRequest`, `CredentialField`, `CredentialFieldOption`, `FileListResponse`, `FolderMove`, `GitHubRepositoryIngestRequest`, `ManualCredentialsAuthResponse` and `ManualCredentialsRequest`.
- The regenerated `client.gen.go` also reorders and rewrites many other generated declarations.
- Migration: delete calls to the removed methods and types. Use the remaining operations, for example `RetrieveChunksRetrieveChunksPost`.

## v0.3.0, 2026-12-30

- Breaking: removed six operations that Morphik's API spec no longer lists. Each had a `Client` method, a `ClientWithResponses` `...WithResponse` method, a `New...Request` builder, a `Parse...Response` function, a response type and the `ClientInterface` entries.
- Removed `QueryCompletionQueryPost`, with `QueryCompletionQueryPostWithBody`, `QueryCompletionQueryPostParams`, `QueryCompletionQueryPostJSONRequestBody` and `QueryCompletionQueryPostResponse`.
- Removed `QueryDocumentIngestDocumentQueryPostWithBody`, with `QueryDocumentIngestDocumentQueryPostParams`, `QueryDocumentIngestDocumentQueryPostMultipartRequestBody` and `QueryDocumentIngestDocumentQueryPostResponse`.
- Removed the chat operations `ListChatConversationsChatsGet`, `GetChatHistoryChatChatIdGet` and `UpdateChatTitleChatsChatIdTitlePatch`, with their `Params` and `Response` types.
- Removed the request and response types those operations used: `CompletionQueryRequest`, `CompletionResponse`, `BodyQueryDocumentIngestDocumentQueryPost`, `DocumentQueryResponse`, `IngestionOptions`, `ChatMessage`, `ChatMessageRole` (with `ChatMessageRoleUser` and `ChatMessageRoleAssistant`) and `ChatTitleResponse`.
- Removed the prompt override types `QueryPromptOverride`, `QueryPromptOverrides`, `EntityExtractionExample`, `EntityExtractionPromptOverride`, `EntityResolutionExample`, `EntityResolutionPromptOverride` and `StructuredCompletion`.
- Migration: delete calls to the removed methods. Nothing was added or renamed.

## v0.2.3, 2026-12-14

- Added the `SupportsSavedModelId` field (`*bool`, JSON `supports_saved_model_id`) to `ModelResponse`.
- Added the optional `AppId` field (`*string`, query parameter `app_id`) to `DeleteCloudAppAppsDeleteParams`. `NewDeleteCloudAppAppsDeleteRequest` sends it when set.
- Nothing was removed or renamed.

## v0.2.2, 2026-12-11

- Raised the minimum Go version in `go.mod` from 1.26.11 to 1.26.12, which fixes three `net/http` vulnerabilities found by govulncheck (GO-2026-7052, GO-2026-7051, GO-2026-7049).
- The development image is based on `golang:1.26.12-trixie` with a new pinned digest.
- Updated the Go version in the setup reference for the go-morphik skill. The exported API is unchanged.

## v0.2.1, 2026-11-20

- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11, which fixes the `net/http` crash GO-2026-6859 found by govulncheck.
- The development image is based on `golang:1.26.11-trixie` with a new pinned digest.
- Updated the Go version in the setup reference for the go-morphik skill. The exported API is unchanged.

## v0.2.0, 2026-10-28

- The client is generated from the spec Morphik's API publishes at `https://api.morphik.ai/openapi.json`. The Stainless-hosted copy of the spec it used before is no longer publicly readable, so scheduled regeneration had stopped.
- Added five operations, including `RetrieveChunksV2`, `MoveFolder` and `MigrateDocument`. Nothing was removed.
- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.2, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `morphik`, a REST client generated with oapi-codegen from Morphik's OpenAPI document (title FastAPI, spec version 0.1.0, OpenAPI 3.1.0). It covers all 67 operations across 58 paths: ingestion, documents, retrieval, queries, models, cloud apps and connectors. Source: [Stainless-hosted spec](https://storage.googleapis.com/stainless-sdk-openapi-specs/morphik%2Fmorphik-2d9291c3821d4053d0cb0f8c0a132c4fccdbc2ce5eca47bd28eb1a4af7c1f123.yml), discovered through the vendor SDK's `.stats.yml`.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` resolves the current Stainless spec URL from `morphik-org/morphik-ts`, downloads the spec, converts nullable unions and exclusive bounds to OpenAPI 3.0 form, and regenerates the client. The spec is not committed.
- Added the `go-morphik` agent skill and Claude Code and Codex plugin manifests.
