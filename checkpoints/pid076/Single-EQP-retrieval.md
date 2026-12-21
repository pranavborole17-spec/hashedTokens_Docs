# Single EQP Retrieval - HashedTokens EDMS

## Completed Work
Implemented all three retrieval modes for the EDMS Single EQP API. The API
retrieves QP data already stored in EDMS; it does not call the original
endpoint.

## Code Reference
- code: https://github.com/pranavborole17-spec/edms/commit/25dddd8297c89fff2dfdb68b53547db3abb3e17a
-code: (History) https://github.com/pranavborole17-spec/edms/commit/ec73c886f4992b87c08d549351dfa5b5022c6ac2
- Repository: `pranavborole17-spec/edms`
- API route: `POST /hashedtokens/edms/api/seqp/`
- Main implementation: `backend/compute/src/devapi/retrieval.rs`
- Webserver handler and validation: `backend/webserver/src/handlers/dev_api.rs`
- Compute task dispatch: `backend/compute/src/bin/child.rs`
- Route registration: `backend/webserver/src/main.rs`
- Callback handling: `backend/webserver/src/handlers/callback.rs`

## Implemented Components
- Collection + endpoint retrieval: finds the endpoint among a collection's
  members and returns its stored request, response, and header data.
- Collection + EQP tag lookup: finds collection members with the requested
  central endpoint tag. The Webserver starts one Compute retrieval per matched
  endpoint and combines the results.
- History + endpoint retrieval: accepts either an endpoint ID (the History
  card identifier) or a numeric History row ID. It verifies the requested
  endpoint belongs to that History entry/card, accepting its full endpoint URL
  or path, then returns that endpoint's stored QPs.
- Request validation for malformed, incomplete, empty, or mixed-mode requests.
- Existing EDMS asynchronous job/callback behavior: the POST returns a
  transaction ID; the final result is available from `GET /jobs/{id}` and the
  Dev API WebSocket.
- API documentation and focused tests.

## Verification
- Compute retrieval tests: 8 passed, covering collection, EQP tag, and
  History retrieval.
- Webserver Dev API tests: 23 passed.
- `cargo check` for Compute and Webserver: passed.
- A live end-to-end run against a running Webserver and spawned Compute
  processes has not yet been confirmed.

## Notes
- History identifiers supported:
  - Endpoint ID, such as `E0001-AAA`, which groups the endpoint's History
    entries.
  - Numeric History row ID, such as `1`, which identifies an individual entry.
- `path-param` is currently an empty object because no separate path-parameter
  storage was identified.
- Tag lookup searches central endpoint tags, not collection-specific
  `endpoint_tags`.