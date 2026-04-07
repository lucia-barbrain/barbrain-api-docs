# BarBrain's Inventory API - User Guide

> **Last Updated:** April 7, 2026
> **Owner:** BarBrain GmbH
> **Status:** Published

This guide explains how to use the BarBrain Inventory API to fetch inventory data programmatically, typically for cron jobs or external integrations.

> **Interactive API Reference:** Explore and test the API in the [Swagger UI](https://app.swaggerhub.com/apis-docs/barbrain/barbrain-inventory-api/1.0.0).

## Overview

The `/fetchInventories` endpoint allows authorized external systems to retrieve detailed inventory data for a company. This is useful for:

- Daily inventory sync to external systems
- Automated reporting and analytics
- Integration with accounting software
- Data backup and archiving

---

## Authentication

### Step 1: Generate an API Token

API tokens are managed by company admins through the BarBrain app or API.

**Through the web app:**

1. Log in with an admin account for your organization
2. Go to Settings → API Tokens Tab
3. Click on "Create First Token"

![API Tokens Tab](images/step1.png)

![Create Token Dialog](images/step2.png)

### Step 2: Store the Token Securely

- Store the token in environment variables or a secrets manager
- Never commit tokens to version control

> **Important:** The token value is only shown once. Store it securely immediately after generation.

![Token Created](images/step3.png)

### Rotating Tokens

Rotate tokens regularly (before expiration). You can rotate tokens in two ways:

1. **Through the web app** (shown below) - for manual rotation by admins
2. **Self-service API** (`POST /rotate-token`) - for automated rotation by the token itself (see [Token Management API](#rotating-a-token-self-service))

![Rotate Token](images/step4.png)

### Revoking Tokens

In case of wanting to revoke an existing token

![Revoke Token](images/step5.png)

---

## Fetching Inventories

### Endpoint

```bash
GET https://api.barbrain.com/v2-live/fetchInventories
```

### Headers

| Header | Value | Required |
| --- | --- | --- |
| Authorization | `Bearer <api_token>` | Yes |

### Query Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `dateFrom` | ISO 8601 | No | Filter inventories created on or after this date |
| `dateTo` | ISO 8601 | No | Filter inventories created on or before this date |

> **Recommended:** When polling on a schedule (e.g., daily cron job), always provide `dateFrom` and `dateTo` to fetch only new inventories. Without date filters, the endpoint returns the **entire inventory history**, which can result in large responses and duplicated data if not handled properly. See [Data Integration Guide](#data-integration-guide) for details.

### Example Requests

**Fetch all inventories:**

```bash
curl -X GET "https://api.barbrain.com/v2-live/fetchInventories" \
  -H "Authorization: Bearer a1b2c3d4e5f6..."
```

**Fetch inventories for a specific date range:**

```bash
curl -X GET "https://api.barbrain.com/v2-live/fetchInventories?dateFrom=2025-01-01T00:00:00Z&dateTo=2025-01-07T23:59:59Z" \
  -H "Authorization: Bearer a1b2c3d4e5f6..."
```

**Fetch inventories from the last 24 hours:**

```bash
# Calculate yesterday's date
DATE_FROM=$(date -u -v-1d +"%Y-%m-%dT00:00:00Z")
DATE_TO=$(date -u +"%Y-%m-%dT23:59:59Z")

curl -X GET "https://api.barbrain.com/v2-live/fetchInventories?dateFrom=${DATE_FROM}&dateTo=${DATE_TO}" \
  -H "Authorization: Bearer a1b2c3d4e5f6..."
```

---

## Response Structure

### Success Response (200 OK)

```json
{
  "requestDate": "2025-01-08T10:30:00Z",
  "dateFrom": "2025-01-07T00:00:00Z",
  "dateTo": "2025-01-08T00:00:00Z",
  "companyId": "comp-123",
  "companyName": "Tapped Bar Munich",
  "totalInventories": 2,
  "inventories": [
    {
      "inventoryId": "inv-001",
      "inventoryDate": "2025-01-07T14:30:00Z",
      "shelfId": "shelf-main",
      "shelfName": "Bar Main Shelf",
      "creatorName": "John Smith",
      "creatorEmail": "john@bar.com",
      "totalValue": 2543.50,
      "totalItems": 45,
      "rows": [
        {
          "productId": "prod-vodka-1",
          "productName": "Vodka Premium",
          "productDescription": "SKU-12345",
          "supplier": "Spirits GmbH",
          "fullUnits": 3.0,
          "openedUnits": 0.5,
          "totalUnits": 3.5,
          "unitSize": "700ml",
          "unitType": "Litre",
          "pricePerUnit": 25.50,
          "depositPerUnit": 0.25,
          "totalValue": 89.25,
          "totalDeposit": 0.875,
          "categoryId": 1,
          "categoryName": "Spirits"
        }
      ]
    }
  ]
}
```

### Response Fields

#### Root Level

| Field | Type | Description |
| --- | --- | --- |
| `requestDate` | string | ISO 8601 timestamp of when the request was made |
| `dateFrom` | string? | The dateFrom filter used (null if not provided) |
| `dateTo` | string? | The dateTo filter used (null if not provided) |
| `companyId` | string | The company ID associated with the API token |
| `companyName` | string | Human-readable company name |
| `totalInventories` | integer | Number of inventories in the response |
| `inventories` | array | List of inventory objects |

#### Inventory Object

| Field | Type | Description |
| --- | --- | --- |
| `inventoryId` | string | Unique identifier for this inventory |
| `inventoryDate` | string | ISO 8601 timestamp when inventory was created |
| `shelfId` | string | Identifier of the shelf inventoried |
| `shelfName` | string | Human-readable shelf name |
| `creatorName` | string | Name of the user who created the inventory |
| `creatorEmail` | string | Email of the user who created the inventory |
| `totalValue` | number | Sum of all row values in this inventory |
| `totalItems` | integer | Number of product rows in this inventory |
| `rows` | array | List of inventory row objects |

#### Inventory Row Object

| Field | Type | Description |
| --- | --- | --- |
| `productId` | string | Unique product identifier |
| `productName` | string | Product name |
| `productDescription` | string? | Optional product description/SKU |
| `supplier` | string? | Supplier name (if set) |
| `fullUnits` | number | Count of full/unopened units |
| `openedUnits` | number | Amount in opened units (in base unit) |
| `totalUnits` | number | Total units (full + opened converted) |
| `unitSize` | string? | Size per unit (e.g., "700ml", "500g") |
| `unitType` | string | Unit type (Litre, Kilogram, Piece, etc.) |
| `pricePerUnit` | number | Purchase price per unit |
| `depositPerUnit` | number | Deposit price per unit |
| `totalValue` | number | Calculated total value for this row |
| `totalDeposit` | number | Calculated total deposit for this row |
| `categoryId` | integer | Product category ID |
| `categoryName` | string | Localized category name |

---

## Error Responses

### 401 Unauthorized

Returned when the API token is invalid, expired, or revoked.

```json
{
  "error": {
    "errorCode": 401,
    "message": "Invalid or expired API token"
  }
}
```

**Possible causes:**

- Token is expired (check expiration date on User's API Token Dashboard)
- Token has been revoked
- Token string is malformed or incorrect
- Missing `Authorization` header

### 404 Not Found

Returned when the company associated with the token no longer exists.

```json
{
  "error": {
    "errorCode": 404,
    "message": "Company not found: comp-123"
  }
}
```

---

## Data Integration Guide

### Understanding the Response Structure

The `/fetchInventories` endpoint returns a **nested structure**:

```
Response
└── inventories[]              ← One entry per inventory (a specific shelf counted at a specific time)
    └── rows[]                 ← One entry per product in that inventory
```

Each **inventory** represents a single stock count event on a specific shelf at a specific time. If your company has 5 shelves counted daily, you will receive 5 inventory objects per day, each containing rows for the products on that shelf.

> **Important:** The same product (same `productId`) will appear in **multiple inventories** if it exists on multiple shelves or was counted on different dates. This is expected behavior — each row represents the stock level of that product at that specific location and time.

### Avoiding Duplicate Data

The `/fetchInventories` endpoint is **stateless** — it returns all inventories matching the requested date range every time it is called. It does not track what has already been fetched. This means:

- Calling the endpoint **twice with the same parameters** returns the **same data**
- Calling the endpoint **without date filters** returns the **entire inventory history**
- Calling the endpoint with **overlapping date ranges** returns inventories that fall in both ranges

If you are syncing data to your own database on a regular schedule, you **must** handle deduplication on your side. Failing to do so will result in duplicated rows growing with every API call.

### Recommended: Use `inventoryId` as a Unique Key

Each inventory object has a unique `inventoryId`. Use this as the primary key or deduplication key when storing data:

| Strategy | Description |
| --- | --- |
| **UPSERT / MERGE** | Before inserting, check if an inventory with the same `inventoryId` already exists. If so, update it instead of creating a duplicate. |
| **INSERT IF NOT EXISTS** | Skip insertion when the `inventoryId` is already present in your database. |
| **Staging table** | Insert raw API responses into a staging table, then merge into your main table using `inventoryId` as the join key. |

**SQL Server example (MERGE):**

```sql
MERGE INTO [dbo].[Inventory] AS target
USING @StagingInventory AS source
ON target.inventoryId = source.inventoryId
WHEN NOT MATCHED THEN
    INSERT (inventoryId, inventoryDate, shelfId, shelfName, creatorName, creatorEmail, totalValue, totalItems)
    VALUES (source.inventoryId, source.inventoryDate, source.shelfId, source.shelfName, source.creatorName, source.creatorEmail, source.totalValue, source.totalItems);
```

For rows within an inventory, the combination of `inventoryId` + `productId` is unique:

```sql
MERGE INTO [dbo].[Row] AS target
USING @StagingRow AS source
ON target.inventoryId = source.inventoryId AND target.productId = source.productId
WHEN NOT MATCHED THEN
    INSERT (productId, productName, fullUnits, openedUnits, totalUnits, pricePerUnit, totalValue, inventoryId)
    VALUES (source.productId, source.productName, source.fullUnits, source.openedUnits, source.totalUnits, source.pricePerUnit, source.totalValue, source.inventoryId);
```

### Recommended: Use Narrow Date Windows

When polling on a schedule, always use `dateFrom` and `dateTo` to request only the data you need:

| Schedule | Recommended parameters |
| --- | --- |
| Daily (e.g., 1 AM) | `dateFrom=yesterday 00:00Z`, `dateTo=today 00:00Z` |
| Hourly | `dateFrom=1 hour ago`, `dateTo=now` |
| Weekly | `dateFrom=7 days ago`, `dateTo=now` |

> **Avoid** calling the endpoint without date filters on a recurring schedule. Without filters, the endpoint returns the full inventory history, and the response size will grow over time.

**Example — Daily sync with narrow window (Python):**

```python
from datetime import datetime, timedelta

# Only fetch inventories created since the last sync
yesterday = datetime.utcnow().replace(hour=0, minute=0, second=0) - timedelta(days=1)
today = datetime.utcnow().replace(hour=0, minute=0, second=0)

data = fetch_inventories(date_from=yesterday, date_to=today)
```

### Summary of Best Practices for Data Integration

1. **Always use `dateFrom` / `dateTo`** to limit the response to new data only
2. **Always deduplicate** using `inventoryId` (for inventories) and `inventoryId` + `productId` (for rows)
3. **Use UPSERT/MERGE** instead of plain INSERT when writing to your database
4. **Store `inventoryId`** as a unique key — this is guaranteed to be unique across all inventories

---

## Code Examples

### Python

```python
import requests
from datetime import datetime, timedelta

API_TOKEN = "your_api_token_here"
BASE_URL = "https://api.barbrain.com/v2-live"

def fetch_inventories(date_from=None, date_to=None):
    headers = {
        "Authorization": f"Bearer {API_TOKEN}"
    }

    params = {}
    if date_from:
        params["dateFrom"] = date_from.isoformat() + "Z"
    if date_to:
        params["dateTo"] = date_to.isoformat() + "Z"

    response = requests.get(
        f"{BASE_URL}/fetchInventories",
        headers=headers,
        params=params
    )

    response.raise_for_status()
    return response.json()

# Fetch last 24 hours
yesterday = datetime.utcnow() - timedelta(days=1)
today = datetime.utcnow()

data = fetch_inventories(date_from=yesterday, date_to=today)
print(f"Found {data['totalInventories']} inventories")

for inventory in data["inventories"]:
    print(f"  - {inventory['shelfName']}: {inventory['totalItems']} items, ${inventory['totalValue']:.2f}")
```

### JavaScript/Node.js

```javascript
const axios = require('axios');

const API_TOKEN = 'your_api_token_here';
const BASE_URL = 'https://api.barbrain.com/v2-live';

async function fetchInventories(dateFrom, dateTo) {
  const params = new URLSearchParams();
  if (dateFrom) params.append('dateFrom', dateFrom.toISOString());
  if (dateTo) params.append('dateTo', dateTo.toISOString());

  const response = await axios.get(`${BASE_URL}/fetchInventories`, {
    headers: {
      'Authorization': `Bearer ${API_TOKEN}`
    },
    params
  });

  return response.data;
}

// Fetch last 24 hours
const yesterday = new Date(Date.now() - 24 * 60 * 60 * 1000);
const today = new Date();

fetchInventories(yesterday, today)
  .then(data => {
    console.log(`Found ${data.totalInventories} inventories`);
    data.inventories.forEach(inv => {
      console.log(`  - ${inv.shelfName}: ${inv.totalItems} items, $${inv.totalValue.toFixed(2)}`);
    });
  })
  .catch(err => console.error('Error:', err.message));
```

### Bash (Cron Job)

```bash
#!/bin/bash

API_TOKEN="your_api_token_here"
OUTPUT_DIR="/var/data/barbrain"

# Calculate date range (last 24 hours)
DATE_FROM=$(date -u -d "yesterday" +"%Y-%m-%dT00:00:00Z")
DATE_TO=$(date -u +"%Y-%m-%dT00:00:00Z")
TODAY=$(date +"%Y-%m-%d")

# Fetch inventories
curl -s -X GET \
  "https://api.barbrain.com/v2-live/fetchInventories?dateFrom=${DATE_FROM}&dateTo=${DATE_TO}" \
  -H "Authorization: Bearer ${API_TOKEN}" \
  -o "${OUTPUT_DIR}/inventory_${TODAY}.json"

# Check if successful
if [ $? -eq 0 ]; then
  echo "Inventory data saved to ${OUTPUT_DIR}/inventory_${TODAY}.json"
else
  echo "Error fetching inventory data" >&2
  exit 1
fi
```

**Crontab entry (run daily at 1 AM):**

```
0 1 * * * /path/to/fetch_inventory.sh >> /var/log/barbrain_sync.log 2>&1
```

---

## Token Management API

📖 **Full API Reference:** [SwaggerHub Documentation](https://app.swaggerhub.com/apis-docs/barbrain/barbrain-inventory-api/1.0.0)

### Creating Token

**Endpoint:** `POST /companies/{companyId}/api-tokens`

**Requirements:**

- Firebase authentication (logged-in admin user and its Firebase token)
- Admin role for the company

**Request:**

```bash
curl -X POST "https://api.barbrain.com/v2-live/companies/{companyId}/api-tokens" \
  -H "Authorization: Bearer <firebase_id_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Daily Inventory Sync",
    "expiresInDays": 30
  }'
```

**Response:**

```json
{
  "id": "token-uuid-123",
  "token": "a1b2c3d4e5f6...64_hex_characters",
  "name": "Daily Inventory Sync",
  "expiresAt": 1734567890000
}
```

> **Important:** The token value is only shown once. Store it securely immediately after generation.

### Listing Tokens

**Endpoint:** `GET /companies/{companyId}/api-tokens`

**Requirements:**

- Firebase authentication (logged-in admin user and its Firebase token)

```bash
curl -X GET "https://api.barbrain.com/v2-live/companies/{companyId}/api-tokens" \
  -H "Authorization: Bearer <firebase_id_token>"
```

### Rotating a Token (Admin)

**Endpoint:** `POST /companies/{companyId}/api-tokens/{tokenId}/rotate`

**Requirements:**

- Firebase authentication (logged-in admin user and its Firebase token)

Rotate tokens before they expire to maintain uninterrupted access.

```bash
curl -X POST "https://api.barbrain.com/v2-live/companies/{companyId}/api-tokens/{tokenId}/rotate" \
  -H "Authorization: Bearer <firebase_id_token>"
```

This returns a new token and immediately revokes the old one.

### Rotating a Token (Self-Service)

**Endpoint:** `POST /rotate-token`

**Requirements:**

- API token authentication (the token to be rotated)

This endpoint allows an API token to rotate itself without requiring Firebase authentication. This is useful for automated systems that need to rotate their own tokens programmatically.

```bash
curl -X POST "https://api.barbrain.com/v2-live/rotate-token" \
  -H "Authorization: Bearer <api_token>"
```

**Response:**

```json
{
  "id": "token-uuid-456",
  "token": "new_token_64_hex_characters...",
  "name": "Daily Inventory Sync",
  "expiresAt": 1737158400000
}
```

The old token is immediately revoked upon successful rotation. Use the new token for all subsequent requests.

**Use case example - Automated rotation in a cron job:**

```bash
#!/bin/bash

# Rotate token and update stored value
NEW_TOKEN_RESPONSE=$(curl -s -X POST "https://api.barbrain.com/v2-live/rotate-token" \
  -H "Authorization: Bearer ${BARBRAIN_API_TOKEN}")

# Extract new token
NEW_TOKEN=$(echo "$NEW_TOKEN_RESPONSE" | jq -r '.token')

if [ "$NEW_TOKEN" != "null" ] && [ -n "$NEW_TOKEN" ]; then
  # Update token in secrets manager or environment
  # Example: aws secretsmanager update-secret --secret-id barbrain-token --secret-string "$NEW_TOKEN"
  echo "Token rotated successfully"
else
  echo "Token rotation failed: $NEW_TOKEN_RESPONSE" >&2
  exit 1
fi
```

### Revoking a Token

**Endpoint:** `DELETE /companies/{companyId}/api-tokens/{tokenId}`

**Requirements:**

- Firebase authentication (logged-in admin user and its Firebase token)

```bash
curl -X DELETE "https://api.barbrain.com/v2-live/companies/{companyId}/api-tokens/{tokenId}" \
  -H "Authorization: Bearer <firebase_id_token>"
```

---

## Best Practices

### Token Security
- Store tokens in environment variables or a secrets manager
- Never log or expose tokens in error messages
- Use HTTPS for all API calls

### Token Rotation
- Set up automated token rotation before expiration
- Default expiration is 30 days; plan rotation at ~25 days
- Use the self-service `POST /rotate-token` endpoint for automated systems
- Store the new token immediately after rotation; the old token is revoked

### Error Handling
- Implement retry logic with exponential backoff
- Alert on repeated 401 errors (indicates token issues)
- Log responses for debugging

### Rate Limiting
- Avoid excessive polling; once per hour is typically sufficient
- Use date filters to minimize response size

### Data Processing
- Parse dates as ISO 8601 strings
- Handle null/optional fields gracefully
- Store raw responses for audit purposes
- **Always deduplicate** using `inventoryId` as a unique key (see [Data Integration Guide](#data-integration-guide))
- Use `dateFrom`/`dateTo` filters to avoid re-fetching the entire history on each call

---

## Support

For issues with the External Inventory API:

- Check token expiration and status
- Verify the company ID matches your token
- Review error response messages
- Contact BarBrain support with your `requestDate` for troubleshooting
