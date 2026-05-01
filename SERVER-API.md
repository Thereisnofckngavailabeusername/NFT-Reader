# NFT Reader API Specification

## Overview

The NFT Reader application communicates with a backend server to fetch NFT data using the provided NFT ID.

## Base URL

```
http://your-server.com/api/
```

Update this in: `app/src/main/java/com/example/nftreader/api/NFTService.kt`

## Endpoints

### 1. Get NFT by ID

**Request**
```
GET /api/nft/{id}
```

**Path Parameters**
- `id` (required, string): Unique NFT identifier

**Response (200 OK)**
```json
{
  "id": "nft-001",
  "name": "Cosmic Dream",
  "description": "A beautiful digital art piece representing the cosmos",
  "image_url": "https://example.com/images/nft-001.jpg",
  "creator": "Artist Alice",
  "price": "2.5",
  "attributes": "Rarity: Rare, Color: Blue, Type: Art",
  "created_at": "2024-01-15T10:30:00Z",
  "contract_address": "0x1234567890abcdef"
}
```

**Response (404 Not Found)**
```json
{
  "error": "NFT not found",
  "id": "invalid-id"
}
```

**Response (500 Server Error)**
```json
{
  "error": "Internal server error"
}
```

## Field Descriptions

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique NFT identifier |
| `name` | string | No | NFT display name |
| `description` | string | No | Detailed description |
| `image_url` | string | No | URL to NFT image |
| `creator` | string | No | Creator/Artist name |
| `price` | string | No | Price in ETH or other currency |
| `attributes` | string | No | Comma-separated attributes |
| `created_at` | string | No | ISO 8601 timestamp |
| `contract_address` | string | No | Smart contract address |

## Response Format Requirements

- All responses must be valid JSON
- Character encoding must be UTF-8
- Content-Type header must be `application/json`
- Optional fields can be null or empty strings

## Error Handling

### Timeout
- Server timeout is 15 seconds (configurable in NFTService.kt)
- Network timeout returns appropriate error message

### Invalid ID
- Non-existent IDs should return 404
- Malformed IDs should return 400 (Bad Request)

### Server Errors
- 5xx errors are handled gracefully
- User sees error message in app

## Authentication (Optional)

If your server requires authentication:

1. **Add headers to NFTService.kt**:
```kotlin
.addInterceptor { chain ->
    val request = chain.request().newBuilder()
        .addHeader("Authorization", "Bearer YOUR_TOKEN")
        .build()
    chain.proceed(request)
}
```

2. **Update AndroidManifest.xml** to include internet permission (already included)

## Rate Limiting (Optional)

If implementing rate limiting:
- Return `429 Too Many Requests` status
- Include `Retry-After` header
- App will display appropriate error message

## CORS (For Web Testing)

If testing with web clients, implement CORS headers:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

## Example Requests

### Using curl
```bash
# Get an NFT
curl http://localhost:5000/api/nft/nft-001

# With custom header
curl -H "Authorization: Bearer token" http://localhost:5000/api/nft/nft-001
```

### Using Android App
- Enter ID: `nft-001`
- Tap "Search"
- App fetches from `/api/nft/nft-001`
- Results display in list

### Using Postman
1. Create new GET request
2. URL: `http://your-server.com/api/nft/nft-001`
3. Send
4. Review response in Body tab

## Versioning

Current API version: **1.0**

Future versions should maintain backward compatibility or use:
- `/api/v2/nft/{id}` for new endpoints
- Update `NFTService.kt` base URL accordingly

## Performance Considerations

- Keep response under 1 MB
- Use image CDN for image_url
- Consider pagination for large datasets
- Implement caching headers (Cache-Control, ETag)

## Testing Checklist

- [ ] GET /api/nft/{valid-id} returns 200
- [ ] GET /api/nft/{invalid-id} returns 404
- [ ] Response contains all required fields
- [ ] Image URL is accessible
- [ ] Attributes string is properly formatted
- [ ] Price format is consistent
- [ ] No CORS errors (for web clients)
- [ ] Timeout handling works (simulate with delays)

## Implementation Examples

See `server-examples/` folder for:
- Node.js/Express implementation
- Python/Flask implementation
- .NET Core implementation

Each includes test data and sample responses.

## Production Checklist

- [ ] Use HTTPS instead of HTTP
- [ ] Implement rate limiting
- [ ] Add authentication if needed
- [ ] Enable CORS properly
- [ ] Implement error logging
- [ ] Add health check endpoint
- [ ] Set up monitoring/alerts
- [ ] Test with actual NFT data
- [ ] Optimize for performance

## Support

For issues:
1. Check server logs
2. Test endpoint with curl
3. Verify JSON response format
4. Check network connectivity
5. Review logcat in Android Studio
