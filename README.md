# Cerivo API documentation

To access the Cerivo API you need 
1. The name of your tenant (aka tenantName, org or site)
2. The id of your tenant (tenantId aka orgId)
3. Username and password for an API user. A Cerivo administrator in your organisation creates the API user in Connection Hub.

With that in hand you can [Authenticate](#authentication) to get an access token, and then you can access the [API](#api).


# Authentication

The Cerivo API is accessed through REST resources, but before you can access those, you need an access token.
You get one by logging in with your API user, and you log in again when it expires.


## Log In / Authentication

To log in, make a POST request on https://app.cerivo.com/pub/api/auth/token/org/{{orgId}} with username and password in the
request body, like this:

`POST https://app.cerivo.com/pub/api/auth/token/org/445b9c97-b76e-4900-a9eb-5c5ad2ce3a5d`
```json
{
    "grant_type": "Bearer",
    "usernameOrEmail": "api-read-only-user",
    "password": "dredhUclIHojl1dBZd@5"
}
```

You can use the above url and credentials to get read-only access to a demo tenant.
The response will be like this:
```json
{
    "accessToken": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJvcmciOiJhcGlkZW1vIiwibmFtZSI6IkFQSSBVc2VyIiwiZXhwIjoxNzExNTMyODA2LCJ1c2VySWQiOiJlNTljN2MzNy1kOWViLTQ4MGUtYWUxZi1mYmU1MzE2MDQ2ZjYiLCJpYXQiOjE3MTE1MjkyMDYsIm9yZ0lkIjoiYWY2ZDBlNzAtMThmNS00MWNlLWI1YmItZGY3MDkzNThkNTIzIiwiZW1haWwiOiJhcGktcmVhZC1vbmx5LXVzZXIiLCJhdXRob3JpdGllcyI6W3siYXV0aG9yaXR5IjoiUkVBRF9PTkxZIn1dLCJtb2R1bGVzIjoie1wic3ViRG9tYWluXCI6XCJhcGlkZW1vXCIsXCJiZXRhRmVhdHVyZXNcIjpbXSxcIm1vZHVsZXNFbmFibGVkXCI6W1wiQVNTRVNTTUVOVFwiLFwiUFJPQ0VTU0lOR19BQ1RJVklUSUVTXCIsXCJSSVNLU19WMlwiLFwiVEFTS19UWVBFU1wiLFwiV1JfTE9HSU5cIixcIkdNQUlMXCJdLFwicXVlc3Rpb25uYWlyZVwiOntcInZlcnNpb25cIjoyfSxcImN1c3RvbWVyc1wiOntcImVuYWJsZWRcIjpmYWxzZX0sXCJyaXNrc1wiOntcImVuYWJsZWRcIjpmYWxzZX0sXCJyaXNrc1YyXCI6e1wiZW5hYmxlZFwiOnRydWV9LFwicHJlbWl1bVwiOntcImxhYmVsc1wiOmZhbHNlfSxcImF6dXJlXCI6e1wiZW5hYmxlZFwiOmZhbHNlfSxcImFkdmFuY2VkQ29udHJvbHNcIjp7XCJlbmFibGVkXCI6ZmFsc2V9LFwiZ29vZ2xlXCI6e1wiZ3N1aXRlXCI6ZmFsc2UsXCJnbWFpbFwiOnRydWUsXCJzc29cIjpmYWxzZX0sXCJncm91cE9yZ2FuaXphdGlvblwiOntcImVuYWJsZWRcIjpmYWxzZX0sXCJraXRvc1wiOntcImVuYWJsZWRcIjpmYWxzZX0sXCJjdXN0b21RdWVzdGlvbm5haXJlXCI6e1wiZW5hYmxlZFwiOmZhbHNlfSxcImdvdmVybmFuY2VcIjp7XCJlbmFibGVkXCI6dHJ1ZSxcImN1c3RvbVwiOmZhbHNlLFwiaXNvMjcwMDJcIjpmYWxzZSxcImlzbzI3NzAxXCI6ZmFsc2UsXCJpc2FlMzAwMFwiOmZhbHNlLFwiaXNvMjcwMDJfMjAyMlwiOmZhbHNlfSxcImNvbnRyYWN0c1wiOntcImVuYWJsZWRcIjpmYWxzZX0sXCJzdWJwcm9jZXNzb3JcIjp7XCJlbmFibGVkXCI6ZmFsc2V9LFwiYXNzZXNzbWVudFwiOntcImVuYWJsZWRcIjp0cnVlfSxcInRvZG9UYXNrRXZhbHVhdGlvblwiOntcImVuYWJsZWRcIjpmYWxzZX0sXCJ1dWlkXCI6XCJhZjZkMGU3MC0xOGY1LTQxY2UtYjViYi1kZjcwOTM1OGQ1MjNcIn0iLCJ1c2VybmFtZSI6bnVsbH0.9C46phmQ0acQu0fSO5YMLYaHeQHpYQHWiJuD4Ay0dRdFM_LIF2x9myOT7Tml2kKwCDDjMiqnlkjuT56fqAqz8g",
    "refreshToken": null,
    "expiresInSeconds": 86400,
    "tokenType": "Bearer"
}
```
__`accessToken`__ and __`tokenType`__ is what you need to provide as bearer token on requests.
Ie. send a HTTP header named "Authorization" with the value constructed by concatenating tokenType and accessToken with a space between.

The access token is a JWT (JSON Web Token). When you decode it (you can do that on eg. https://jwt.io), you will see that it has these properties (and more):
```json
{
  "org": "apidemo",
  "name": "API User",
  "exp": 1711532806,
  "userId": "3e39bc34-881a-413d-8a20-527af8e7ca02",
  "iat": 1711529206,
  "orgId": "445b9c97-b76e-4900-a9eb-5c5ad2ce3a5d",
  ... (other properties removed for brevity)
}
```
JWTs are described in great detail in [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519), but the only thing you really need to use is the
expiry time (the `exp` property). It is a Unix timestamp, and it tells when the token expires.
Please do not make any requests with expired tokens. Before each request, check if the token is still valid, and if it is
about to expire, log in again as described above.

__`expiresInSeconds`__ tells for how long the access token is valid: 24 hours for an API user.

__`refreshToken`__ is always `null`. The API does not support refreshing tokens; a request with
`"grant_type": "token_refresh"` is rejected with `400`.

## Keeping a token

Reuse one access token for all your requests until it is about to expire, and then log in again. Keep the token in one
place that all parts of your integration share, and log in from there: if several workers log in as the same API user
at the same moment, some of those logins can fail.

## Changing password

An API user can change its own password with the `setMyPassword` operation:

`POST https://app.cerivo.com/pub/api/org/{{orgId}}/auth/setMyPassword`
```json
{
  "newPassword": "string"
}
```

# API

The API is a basic REST API documented with OpenAPI (Swagger). For an introduction to Swagger please refer to [swagger.io/specification/v3](https://swagger.io/specification/v3/).

The OpenAPI file (yaml) is available at https://app.cerivo.com/pub/api/api-docs.yaml

You can use the Swagger Editor to browse our API. Import our OpenAPI file here: [Swagger Editor](https://editor-next.swagger.io/).
The Swagger Editor can also help you generate client code in various languages. 

Another good tool for working with REST APIs is Postman.

You can import the OpenAPI file into Postman, and then you can use the Postman collection to make requests to the API

Regardless which tool you use, you need to first get an access token as described in the [Authentication](#authentication) section, and provide that in the `Authorization` header on all requests.

The OpenAPI file is generated from the running API, so it is always current: it is the reference for every endpoint, field, filter
and error response. The sections below cover only behaviour that spans several endpoints.

## Pagination and ordering


Key elements for pagination and sorting:

__`page`__:
Zero-based page index (0..N). The page to be returned.

__`size`__:
The size of the page to be returned

__`sort`__:
Sorting criteria in the format: property,(asc|desc). Default sort order is ascending. Multiple sort criteria are supported.


## List filters

List endpoints such as `GET /systems` take filters as query parameters. To give a filter several
values, repeat the parameter; a resource matches when it has any of them. When you combine filters, a resource must match
every one:

`GET https://app.cerivo.com/pub/api/org/{{orgId}}/systems?systemTypeIds={{typeA}}&systemTypeIds={{typeB}}&lifecycleStages=ACTIVE`

returns the active systems that have type A or type B (or both).


## Errors

Check the status code first. When Cerivo refuses a request for a reason you can fix, such as a `400` for an unknown option
id or a `422` for a change to a read-only field, the response body is a short explanation in plain text
(`Content-Type: text/plain`), for example:

```
Patching failed. Must not change 'id'.
```

Show or log the text, but don't parse it: the wording can change. Other errors, and every `5xx`, have a generic body with
a `requestId`; please quote it when you contact Cerivo about the error.



## Custom fields

Tenants can define their own fields on systems, vendors and contracts. List them with:

`GET https://app.cerivo.com/pub/api/org/{{orgId}}/custom-field-definitions?resourceType=SYSTEM`

`resourceType` is optional (`SYSTEM`, `VENDOR` or `CONTRACT`); leave it out to get the fields of all three.
Each definition has an `id`, a `name`, a `type` (`SINGLE_SELECT`, `MULTI_SELECT` or `TEXT_AREA`) and, for select fields,
its `options` in display order. Definition and option ids stay the same when a field or option is renamed, so key your
integration on ids, not names. Only fields on resource types your API user may read are returned, and the list is empty
when the tenant has not enabled custom fields.

Systems and vendors carry their values in a `customFields` map, keyed by definition id, holding an entry only for fields that have a value:
```json
"customFields": {
    "3f2a6c1e-8d4b-4f7a-9e2c-1b5d7a9c3e4f": { "type": "SINGLE_SELECT", "options": [{ "id": "9c1e4b7d-2a5f-4c8e-b3d6-7f1a2e9b4c5d", "label": "High" }] },
    "7b44d2e9-1c6a-4b3f-8e5d-9a2c4f7b1e6d": { "type": "TEXT_AREA", "text": "Owned by IT ops" }
}
```
To write values, send the map on `POST`, or patch it with JSON Patch: send `options` (by id) for a select field and `text` for a
`TEXT_AREA` field; `type` and option labels are ignored. Removing an entry clears that field:
```json
[
    { "op": "add", "path": "/customFields/3f2a6c1e-8d4b-4f7a-9e2c-1b5d7a9c3e4f", "value": { "options": [{ "id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d" }] } },
    { "op": "remove", "path": "/customFields/7b44d2e9-1c6a-4b3f-8e5d-9a2c4f7b1e6d" }
]
```
A value that does not fit its definition (unknown field or option, more than one option on a `SINGLE_SELECT`, text on a
select field) is rejected with `400` and nothing is changed.

Webhook payloads for systems and vendors include `customFields` as well, and changing only a custom field value sends an `UPDATE`.
In a webhook payload `customFields` holds the values at the time of delivery; it is `null` if they could not be read.


## Option fields

Fields whose values come from a list the tenant maintains in Settings, such as a system's `labels`, `systemTypes`,
`identityAccessManagement` and `accessibility`, are returned as objects with an `id` and a `text`. To write them, send the option's `id`;
the `text` is only for display. As with custom fields, key your integration on ids: they stay the same when an option is renamed.

To turn ids into names, or to find the id to send, read the option lists:

- `GET https://app.cerivo.com/pub/api/org/{{orgId}}/settings` lists the option lists the API serves, each with the fields that use it.
- `GET https://app.cerivo.com/pub/api/org/{{orgId}}/settings/{{key}}`, for example `/settings/vendor-types`, returns the options of
  one list in the tenant's order.

Company and department ids work the same way. `GET /companies` lists the tenant's companies, which `companyIds` point at.
`GET /departments` lists their departments, which `scopeDepartmentIds` point at. The `departments` field of systems,
vendors and risks is an option list instead: read it with `GET /settings/departments`.


## Read-only fields

Fields marked `readOnly` in the OpenAPI file are set by Cerivo, not through the API. They are ignored when you create a resource
with `POST`. A JSON Patch that changes one is rejected with `422` and nothing is changed, so you can send back a resource
you read without removing them first.


## Task status

Tenants can rename task statuses and add their own, so a task carries two status fields:

- __`statusId`__ is the task's exact status. `GET https://app.cerivo.com/pub/api/org/{{orgId}}/task-statuses` lists the statuses in
  the tenant's order, with each one's `name` and the simplified `status` it maps to.
- __`status`__ is that status simplified to `TODO`, `IN_PROGRESS` or `DONE`, for integrations that don't need the tenant's own statuses.
  Every resolved status, such as Will not do, counts as `DONE`, and a status the tenant added counts as `IN_PROGRESS`.

To change a task's status, send either field. When you send both, `statusId` wins.



## Vendor sub-processors

A vendor's sub-processors are listed in its `subprocessors`, one entry per sub-processor, each with the locations where it
processes the vendor's data. Each sub-processor is itself a vendor record with `providerType` `SUBPROCESSOR`, so:

- `GET /vendors` returns only `providerType` `VENDOR` records unless you ask for `providerType=SUBPROCESSOR`. Before
  sub-processors were added to the API, it returned both kinds mixed together.
- Vendor webhooks are sent only for `VENDOR` records. Adding, changing or removing a sub-processor sends an `UPDATE` for
  the vendor it is listed under, carrying the new `subprocessors`.

Add, change and remove sub-processors with the `/vendors/{id}/subprocessors` endpoints; `subprocessors` can't be changed
with `PATCH`. A sub-processor can also be a vendor in its own right, or be listed under several vendors. Its locations
belong to the vendor it is listed under and can always be changed, but its name and description can be changed only when
no other vendor lists it and it is not a vendor in its own right (otherwise `422`). Removing it deletes its record only in
that same case.



## Reference Documentation

- JWT (rfc7519): https://datatracker.ietf.org/doc/html/rfc7519
- Swagger OpenAPI Specification: https://swagger.io/specification/v3/
- Pagination (Spring): https://docs.spring.io/spring-data/rest/reference/paging-and-sorting.html
- JSON Patch (rfc6902): https://datatracker.ietf.org/doc/html/rfc6902



