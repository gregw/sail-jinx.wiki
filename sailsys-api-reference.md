# SailSys REST API Reference
*Reverse-engineered from HAR capture of app.sailsys.com.au. Sufficient to implement auth and handicap update flows in Java.*

---

## 1. Base URLs

| Surface | Base URL |
|---|---|
| API | `https://api.sailsys.com.au/api/v1` |
| App (browser) | `https://app.sailsys.com.au` |

All API calls are HTTPS. The API is served separately from the Angular front end, with CORS configured to allow `https://app.sailsys.com.au`.

---

## 2. Authentication

### 2.1 Mechanism

SailSys uses a **custom session token**, not JWT Bearer or cookies. The token is a plain opaque string returned in the login response body and passed on every subsequent request as a custom request header named `sessiontoken`.

There is **no XSRF token, no cookie, no `Authorization: Bearer` header**. The `sessiontoken` header is the sole credential on all authenticated calls.

### 2.2 Login endpoint

```
POST https://api.sailsys.com.au/api/v1/auth
```

**Request headers** (required on every API call - see Section 3):
```
Content-Type: application/json
app: 0
apptimezone: Australia/Sydney
apptimezoneoffset: 10
sessiontoken:                   ← empty string on login
```

**Request body:**
```json
{
  "email": "user@example.com",
  "password": "secret",
  "twoFactorAuthCode": ""
}
```

**Response (HTTP 200):**
```json
{
  "data": {
    "user": {
      "id": 956,
      "firstname": "Greg",
      "surname": "Wilkins",
      "email": "gregw@wiltel.org",
      "isSysAdmin": false,
      "role": 2,
      "clubAdminPositions": [
        {
          "club": {
            "id": 23,
            "shortName": "MYC",
            "longName": "Manly Yacht Club"
          },
          "adminLevel": 0
        }
      ]
    },
    "sessionToken": "DowEl7dKeAOpXffAbPROSWduz4HPb4pUcrm7OIGxN8MPxaxARX",
    "twoFactorAuthRequired": false
  },
  "result": "success",
  "httpCode": 200,
  "errorMessage": null
}
```

Extract `data.sessionToken` and include it in `sessiontoken` header on all subsequent requests.

---

## 3. Common Request Headers

These headers must be present on **every** API call, authenticated or not.

| Header | Value | Notes |
|---|---|---|
| `Content-Type` | `application/json` | Always |
| `app` | `0` | Constant; identifies the web client |
| `apptimezone` | `Australia/Sydney` | IANA timezone of the client |
| `apptimezoneoffset` | `10` | UTC offset in hours (adjust for DST: 11 in summer) |
| `sessiontoken` | `<token>` | Empty string before login; token thereafter |

No `Authorization` header. No cookies required.

---

## 4. Standard Response Envelope

All endpoints return the same outer envelope:

```json
{
  "data": { ... },
  "result": "success",
  "httpCode": 200,
  "errorMessage": null,
  "errorObject": null,
  "log": null
}
```

Check `result == "success"` and `httpCode == 200` for success. On failure, `errorMessage` is populated.

---

## 5. Key Identifiers (MYC-specific)

| Entity | ID | Notes |
|---|---|---|
| Club | `23` | MYC club ID |
| Series (2026 Winter) | `4915` | Changes each season |
| Division Div 1 | `13779` | |
| Division Div 2 | `13780` | |
| Division Yachts | `13778` | |
| Handicap definition (PHS) | `5` | `shortName: "PHS"`, `fullName: "SailSys PHS"` |

Boat IDs and race IDs are per-boat and per-race and must be fetched dynamically (see Section 7).

---

## 6. Handicap Update Flow

This is the primary write operation needed for the MYC twilight handicap system.

### Step 1 - Fetch current series entries (to get boat IDs and current handicaps)

```
PUT https://api.sailsys.com.au/api/v1/series/{seriesId}/entries
```

Note: despite being a data fetch, the app uses PUT here (not GET), presumably because the filter payload is too complex for query params.

**Request body:**
```json
{
  "pageSize": 1000,
  "pageNumber": 0,
  "totalItemsCount": 0,
  "hasNextPage": true,
  "items": [],
  "divisionId": null,
  "subSeriesId": null,
  "requiredStages": null,
  "handicapId": null
}
```

**Response:** Array of entry objects under `data`. Each entry includes:
- `boatId` - integer, use as path parameter for handicap updates
- `boatName`, `boatSailNumber`
- `divisionId`, `divisionName`
- `handicaps[].value` - current handicap TCF value
- `handicaps[].definition.id` - handicap definition id (5 for PHS)

### Step 2 - Update a boat's handicap

```
PUT https://api.sailsys.com.au/api/v1/series/{seriesId}/entries/{boatId}/handicaps
```

**Request body** (array, even for a single handicap):
```json
[
  {
    "createdFromId": null,
    "definitionId": 5,
    "value": 1.0201,
    "spinnakerType": 3,
    "appliesFrom": null
  }
]
```

Field notes:
- `definitionId`: always `5` for PHS at MYC
- `value`: the new TCF as a decimal (e.g. `1.0201`)
- `spinnakerType`: `3` = both spinnaker and non-spinnaker; `1` = spinnaker only; use `3` for pursuit races where division handles spinnaker config
- `createdFromId`: null (not copying from another handicap)
- `appliesFrom`: null (effective immediately)

**Response:** Full entry detail object under `data`, including `boatHandicaps[].value` confirming the written value. Use this for read-back verification.

---

## 7. Other Endpoints Observed

### GET current user

```
GET https://api.sailsys.com.au/api/v1/users
```

Returns the authenticated user profile. Useful to confirm auth is working and to retrieve `clubAdminPositions[].club.id`.

### GET handicap history for a boat

```
GET https://api.sailsys.com.au/api/v1/boats/{boatId}/handicaps?divisionId={divisionId}&definitionId={definitionId}
```

Returns an array of historical handicap records across all clubs and series. Each item has:
- `id`, `value`, `raceDate`, `seriesName`, `clubShortName`
- `spinnakerType`, `assignedSpinnakerType`

Useful for audit and for seeding the initial TCF from the boat's PF history.

### GET race start times

```
GET https://api.sailsys.com.au/api/v1/races/{raceId}/startTimes
```

Returns per-boat start time data for a pursuit race. Each item includes:
- `id` (boatId), `offset` (string like `"+7.00001434833333 mins"`), `startTimeLocal` (HH:MM string)
- Full boat and skipper profile, current handicap

Note: the `offset` field is a human-readable string, not a clean numeric. Parse with care.

### GET race status

```
GET https://api.sailsys.com.au/api/v1/races/{raceId}/status
```

Returns race metadata including `status`, `entriesCount`, `handicapAndStartTimeStatus`.

### GET races list

```
GET https://api.sailsys.com.au/api/v1/races/current?pageNumber=0&clubId={clubId}
```

Returns the current/upcoming race list for a club.

### PUT race division timing

```
PUT https://api.sailsys.com.au/api/v1/races/{raceId}/timing
```

Sets start times and course configuration per division. Request body is an array:

```json
[
  {
    "divisionId": 13779,
    "divisionName": "Div 1",
    "startTimeLocal": "2026-05-17T12:17:00.000",
    "raceType": 0,
    "startTimeUtc": "2026-05-17T02:17:00.000",
    "courseLength": 8,
    "isAbandoned": false,
    "isShortened": false
  }
]
```

Both local and UTC times are required. `raceType: 0` = pursuit.

---

## 8. Java Implementation Notes

### HTTP client

Use Jetty `HttpClient` (matching the server-side Jetty dependency). Key requirements:
- Set `Content-Type: application/json` on all requests
- Set `app`, `apptimezone`, `apptimezoneoffset` headers as constants
- Set `sessiontoken` header: empty string before login, token value after
- Jetty HttpClient handles gzip decompression automatically

### Session management

```java
public class SailSysClient {
    private static final String BASE = "https://api.sailsys.com.au/api/v1";
    private final HttpClient httpClient;
    private String sessionToken = "";

    private Request baseRequest(String path) {
        return httpClient.newRequest(BASE + path)
            .header("Content-Type", "application/json")
            .header("app", "0")
            .header("apptimezone", "Australia/Sydney")
            .header("apptimezoneoffset", "10")
            .header("sessiontoken", sessionToken);
    }

    public void login(String email, String password) throws Exception {
        String body = """
            {"email":"%s","password":"%s","twoFactorAuthCode":""}
            """.formatted(email, password);
        ContentResponse resp = baseRequest("/auth")
            .method(HttpMethod.POST)
            .body(new StringRequestContent("application/json", body))
            .send();
        // parse JSON, extract data.sessionToken
        sessionToken = parseSessionToken(resp.getContentAsString());
    }
}
```

### Handicap update with read-back verification

```java
public void updateHandicap(int seriesId, int boatId, double newValue) throws Exception {
    String body = """
        [{"createdFromId":null,"definitionId":5,"value":%s,"spinnakerType":3,"appliesFrom":null}]
        """.formatted(newValue);
    ContentResponse resp = baseRequest("/series/%d/entries/%d/handicaps".formatted(seriesId, boatId))
        .method(HttpMethod.PUT)
        .body(new StringRequestContent("application/json", body))
        .send();
    // parse response, verify boatHandicaps[0].value == newValue
}
```

### JSON serialisation

Use Jackson (`jackson-databind`) for all JSON parsing and serialisation, consistent with Jetty's own dependencies. Credentials and series IDs are injected from the YAML config file at startup via SnakeYAML.

### Error handling

- Check HTTP status code first; non-200 indicates infra/auth error
- Check `result` field in envelope: `"success"` or error string
- Check `errorMessage` field for human-readable detail
- Always read back after write and compare values before reporting success
- Re-login on 401 response (token expiry behaviour is unknown)

### Rate limiting

No rate limit headers observed, but SailSys serves 50+ clubs. Apply a 200-500ms delay between batch writes. Do not parallelise write operations.

---

## 9. What Was Not Observed

The following were not captured in this session and will need further investigation or inference from the read endpoints:

- **Fetching all races in a series** - likely `GET /api/v1/series/{seriesId}/races` by analogy
- **Recording finish times / results** - a separate write endpoint, not yet captured
- **Bulk handicap update** - no evidence of a batch endpoint; assume per-boat PUT calls are required
- **Token expiry** - unknown. Implement re-login on 401 response.
- **SignalR / WebSocket** - a `raceHub` SignalR connection was negotiated (`POST /raceHub/negotiate`) for real-time race updates. Not required for the handicap update workflow.
