# Quick Reference Guide

## 📋 Checklist

- [ ] Open project in Android Studio
- [ ] Gradle sync completes successfully
- [ ] Choose a server implementation (Node.js / Python / .NET)
- [ ] Start the server on your machine
- [ ] Find your computer's IP address
- [ ] Update base URL in NFTService.kt
- [ ] Build and run the app
- [ ] Test with sample NFT IDs (nft-001, nft-002, nft-003)

## 🔍 Key Files to Edit

### 1. Update Server URL
**File**: `app/src/main/java/com/example/nftreader/api/NFTService.kt`

**Line to change**:
```kotlin
.baseUrl("http://your-server.com/api/")
```

**Change to**:
```kotlin
.baseUrl("http://192.168.x.x:5000/api/")  // Replace with your IP
```

### 2. Add NFC Support (Optional)
**File**: `app/src/main/AndroidManifest.xml`

**Add permission**:
```xml
<uses-permission android:name="android.permission.NFC" />
```

**File**: `app/src/main/java/com/example/nftreader/MainActivity.kt`

**Implement method**:
```kotlin
private fun showScanDialog() {
    // Add NFC reading logic
}
```

### 3. Custom Colors
**File**: `app/src/main/res/values/colors.xml`

```xml
<color name="primary_blue">#YOUR_COLOR</color>
```

## 🌐 Server Command Reference

### Start Node.js Server
```bash
cd server-examples/nodejs
npm install
npm start
```
**URL**: `http://localhost:5000/api/`

### Start Python Server
```bash
cd server-examples/python
pip install -r requirements.txt
python server.py
```
**URL**: `http://localhost:5000/api/`

### Start .NET Server
```bash
cd server-examples/dotnet
dotnet run
```
**URL**: `http://localhost:5000/api/`

## 🔧 Build Commands

### Debug Build
```bash
./gradlew assembleDebug
```
Output: `app/build/outputs/apk/debug/app-debug.apk`

### Release Build
```bash
./gradlew assembleRelease
```
Output: `app/build/outputs/apk/release/app-release.apk`

### Clean Build
```bash
./gradlew clean build
```

## 📱 Running on Device

### Android Studio
1. Connect device or start emulator
2. Click Run button (or Shift+F10)
3. Select device
4. Click OK

### Command Line
```bash
./gradlew installDebug
```

## 🧪 Testing API

### With curl
```bash
# Test if server is running
curl http://localhost:5000/api/health

# Get an NFT
curl http://localhost:5000/api/nft/nft-001

# Get all NFTs
curl http://localhost:5000/api/nfts
```

### With browser
- Open: `http://localhost:5000/api/nft/nft-001`
- Should see JSON response

## 🐛 Common Problems

| Problem | Solution |
|---------|----------|
| "Cannot resolve symbol" | Right-click project → Gradle → Refresh All Projects |
| "Connection refused" | Check server is running, verify IP/port |
| "HTTP 404 Not Found" | Check endpoint URL matches server |
| "Timeout" | Increase timeout in NFTService.kt or check network |
| "Images not loading" | Verify image_url is valid URL |

## 🚀 First Time Setup (5 minutes)

1. **Open Android Studio**
   ```
   File → Open → C:\NFT
   ```

2. **Wait for sync** (2-3 minutes)

3. **Start server** (choose one):
   ```bash
   cd server-examples/nodejs
   npm install && npm start
   ```

4. **Find your IP**
   ```bash
   ipconfig
   ```
   Look for IPv4 Address (e.g., 192.168.1.100)

5. **Update URL in NFTService.kt**
   ```kotlin
   .baseUrl("http://192.168.1.100:5000/api/")
   ```

6. **Run app** (Shift+F10 or click Run)

7. **Test**: Enter `nft-001` and click Search

## 📊 Architecture

```
User Input → MainActivity
    ↓
Search/Scan → NFTService (Retrofit)
    ↓
HTTP GET /api/nft/{id} → Server
    ↓
JSON Response → NFTData (Model)
    ↓
DetailActivity → Display Results
```

## 🔗 API Response Structure

```json
{
  "id": "string",           // Required
  "name": "string",         // Optional
  "description": "string",  // Optional
  "image_url": "string",    // Optional (must be valid URL)
  "creator": "string",      // Optional
  "price": "string",        // Optional
  "attributes": "string",   // Optional
  "created_at": "string",   // Optional (ISO 8601)
  "contract_address": "string" // Optional
}
```

## 📦 Dependencies

- Retrofit 2.9.0 (API calls)
- OkHttp 4.11.0 (HTTP client)
- Glide 4.16.0 (Image loading)
- Material Design 3 (UI)
- Coroutines 1.7.3 (Async)

## 🎓 Learning Resources

- [Android Docs](https://developer.android.com)
- [Retrofit Guide](https://square.github.io/retrofit/)
- [Kotlin Docs](https://kotlinlang.org/docs/home.html)
- [Material Design](https://m3.material.io)

## 📞 Support

1. Check [README.md](README.md) for full documentation
2. Review [SERVER-API.md](SERVER-API.md) for API details
3. Check [SETUP.md](SETUP.md) for detailed setup
4. See server-examples/ for implementation references

## ⏱️ Expected Time

- Setup: 5 minutes
- First test: 10 minutes
- Custom integration: 1-2 hours
- Production deployment: 2-4 hours

---

**Version**: 1.0  
**Updated**: May 2026  
**Status**: Production Ready
