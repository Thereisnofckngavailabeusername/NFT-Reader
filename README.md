# NFT Reader Android App

A complete Android application for reading NFT data by ID and displaying information from a backend server.

## Project Structure

```
NFT/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/nftreader/
│   │       │   ├── MainActivity.kt              # Main activity with search UI
│   │       │   ├── DetailActivity.kt            # Details display activity
│   │       │   ├── adapter/
│   │       │   │   └── NFTAdapter.kt            # RecyclerView adapter
│   │       │   ├── api/
│   │       │   │   └── NFTService.kt            # Retrofit API service
│   │       │   └── model/
│   │       │       └── NFTData.kt               # Data model
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   ├── activity_main.xml        # Main UI layout
│   │       │   │   ├── activity_detail.xml      # Detail UI layout
│   │       │   │   └── item_nft.xml             # List item layout
│   │       │   ├── values/
│   │       │   │   ├── colors.xml
│   │       │   │   ├── strings.xml
│   │       │   │   └── themes.xml
│   │       │   ├── drawable/
│   │       │   │   ├── ic_launcher.xml
│   │       │   │   └── ic_back.xml
│   │       │   └── xml/
│   │       │       ├── backup_rules.xml
│   │       │       └── data_extraction_rules.xml
│   │       └── AndroidManifest.xml
│   ├── build.gradle.kts
│   └── proguard-rules.pro
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── README.md
```

## Features

- **Search NFT by ID**: Enter an NFT ID and search for its data
- **NFC Scanning**: Framework for NFC scanning (ready to implement)
- **Detail View**: Display full NFT information including image, description, price, and attributes
- **Network Requests**: Async API calls using Retrofit and Coroutines
- **Modern UI**: Material Design 3 components
- **Image Loading**: Glide for efficient image loading and caching

## Setup Instructions

### Prerequisites

- Android Studio (latest version)
- Android SDK 24+ (minimum)
- Target SDK 34
- Kotlin 1.9.0+

### Installation Steps

1. **Clone or copy the project** to your machine
2. **Open in Android Studio**:
   - File → Open → Select the NFT folder
   - Android Studio will sync Gradle automatically

3. **Configure Server URL**:
   - Open `app/src/main/java/com/example/nftreader/api/NFTService.kt`
   - Replace `http://your-server.com/api/` with your actual server URL
   - The app expects a `/nft/{id}` endpoint that returns NFT data

4. **Build the Project**:
   ```
   ./gradlew build
   ```

5. **Run on Emulator or Device**:
   - Connect your Android device or start an emulator
   - Click "Run" or use: `./gradlew installDebug`

## API Specification

### Expected Server Response

The backend should provide an endpoint: `GET /api/nft/{id}`

**Response Format (JSON)**:
```json
{
  "id": "nft-12345",
  "name": "Cool NFT",
  "description": "A beautiful digital collectible",
  "image_url": "https://example.com/images/nft.png",
  "creator": "Artist Name",
  "price": "2.5",
  "attributes": "Rarity: Rare, Color: Blue",
  "created_at": "2024-01-15",
  "contract_address": "0x123456..."
}
```

## Dependencies

- **Retrofit 2.9.0**: REST API client
- **OkHttp 4.11.0**: HTTP client with logging
- **Gson**: JSON serialization/deserialization
- **Coroutines 1.7.3**: Async operations
- **Glide 4.16.0**: Image loading and caching
- **Material Design 3**: UI components
- **AndroidX Libraries**: Modern Android support

## Key Classes

### MainActivity.kt
- Handles NFT search by ID
- Displays list of NFTs in RecyclerView
- Manages UI state (loading, error, success)

### DetailActivity.kt
- Shows detailed information for a single NFT
- Displays image, description, price, and attributes
- Handles navigation back to main screen

### NFTService.kt
- Configures Retrofit HTTP client
- Defines API endpoints
- Handles network requests with error handling

### NFTAdapter.kt
- RecyclerView adapter for displaying NFT list
- Loads images using Glide
- Handles item click events

## Customization

### Change Colors
Edit `app/src/main/res/values/colors.xml`:
```xml
<color name="primary_blue">#2196F3</color>
```

### Change Server URL
Edit `NFTService.kt`:
```kotlin
.baseUrl("https://your-api.com/api/")
```

### Add NFC Support
1. Add NFC permissions in `AndroidManifest.xml`:
   ```xml
   <uses-permission android:name="android.permission.NFC" />
   ```
2. Implement NFC reader in the `showScanDialog()` method of `MainActivity.kt`

## Building for Release

1. **Generate Signed APK**:
   - Build → Generate Signed Bundle / APK
   - Create or select your keystore
   - Choose Release variant

2. **ProGuard/R8 Configuration**:
   - ProGuard rules are configured in `app/proguard-rules.pro`

## Troubleshooting

### Network Errors
- Check that your server URL is correct in `NFTService.kt`
- Ensure `android:usesCleartextTraffic="true"` in `AndroidManifest.xml` for HTTP (not HTTPS)
- Check logcat for detailed error messages

### Image Not Loading
- Verify the `image_url` in the API response is a valid URL
- Ensure internet permission is granted

### Gradle Sync Fails
- Delete `.gradle` folder
- File → Invalidate Caches
- Retry sync

## Testing

### Test API Connection
Use curl to test your backend:
```bash
curl http://your-server.com/api/nft/test-id
```

### Test with Mock Data
The app will work with any server returning the expected JSON format.

## Future Enhancements

- [ ] NFC tag reading implementation
- [ ] Wallet integration (MetaMask, WalletConnect)
- [ ] NFT transaction history
- [ ] Favorites/bookmarking
- [ ] Share NFT functionality
- [ ] Dark theme support
- [ ] Offline caching
- [ ] QR code scanning

## License

This project is provided as-is for NFT reader functionality.

## Support

For issues or questions, check:
1. Logcat for error messages
2. API response format matches expected schema
3. Server is accessible from your network
