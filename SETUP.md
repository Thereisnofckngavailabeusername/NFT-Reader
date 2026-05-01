# NFT Reader - Setup Guide

## Quick Start

1. **Open in Android Studio**
   - File → Open → Select C:\NFT folder
   - Wait for Gradle sync to complete

2. **Configure Your Server**
   - Open: `app/src/main/java/com/example/nftreader/api/NFTService.kt`
   - Change line with `.baseUrl("http://your-server.com/api/")`
   - Replace with your actual server URL

3. **Build & Run**
   - Click the Run button (or Shift+F10)
   - Select your device/emulator

## Server API Requirements

Your backend must provide:

**Endpoint**: `GET /api/nft/{id}`

**Response Format**:
```json
{
  "id": "nft-001",
  "name": "My NFT",
  "description": "A test NFT",
  "image_url": "https://example.com/image.jpg",
  "creator": "Creator Name",
  "price": "1.5",
  "attributes": "Rarity: Rare, Type: Art",
  "created_at": "2024-01-15",
  "contract_address": "0xabc123..."
}
```

**All fields except `id` can be null/empty**

## Development Workflow

### Testing API Response
```bash
# Test your endpoint with curl
curl http://your-server.com/api/nft/test-nft-id
```

### Common Issues

**Issue**: App crashes on search
- **Solution**: Check logcat for errors, ensure API is responding with correct JSON

**Issue**: Images not loading
- **Solution**: Verify `image_url` is a valid URL in your API response

**Issue**: Network timeout
- **Solution**: Check timeout values in `NFTService.kt` (currently 15 seconds)

## Features Overview

### MainActivity
- **Search Input**: Enter NFT ID to search
- **Scan Button**: Placeholder for NFC scanning
- **List Display**: Shows search results

### DetailActivity
- **Full Information**: Displays complete NFT data
- **Image Display**: Shows NFT image using Glide
- **Navigation**: Back button returns to main screen

## Customization Options

### Change Colors
Edit `app/src/main/res/values/colors.xml`

### Change Timeouts
Edit `NFTService.kt`:
```kotlin
.connectTimeout(15, TimeUnit.SECONDS)  // Change 15 to your value
```

### Add Permissions
Edit `AndroidManifest.xml` in permissions section

## Building APK

### Debug APK
```bash
./gradlew assembleDebug
# Output: app/build/outputs/apk/debug/app-debug.apk
```

### Release APK
```bash
./gradlew assembleRelease
# (Requires signing configuration)
```

## Testing with Sample Server

Create a simple test server with Python/Flask:

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/api/nft/<nft_id>')
def get_nft(nft_id):
    return jsonify({
        "id": nft_id,
        "name": f"NFT {nft_id}",
        "description": "Test NFT from Flask",
        "image_url": "https://via.placeholder.com/300",
        "creator": "Test Creator",
        "price": "2.5",
        "attributes": "Type: Test"
    })

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

Then update the app's base URL to: `http://YOUR_COMPUTER_IP:5000/api/`

## Next Steps

1. ✅ Create Android app structure
2. ✅ Implement API integration
3. ⏳ Add NFC reading capability
4. ⏳ Add wallet integration
5. ⏳ Implement caching
6. ⏳ Add sharing functionality
