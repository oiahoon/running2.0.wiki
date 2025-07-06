# Nike Run Club Integration Setup 🏃‍♂️

Complete guide to connecting your Nike Run Club account with Running Page 2.0.

## 🎯 Overview

Nike Run Club (NRC) integration allows you to:
- ✅ **Import all your runs and walks** from Nike Run Club
- ✅ **Automatic sync** every 6 hours
- ✅ **GPS route visualization** with our static map system
- ✅ **Detailed metrics** including pace, elevation, heart rate
- ✅ **Historical data** - import all your past activities
- ✅ **Photos and notes** - preserve your activity memories

## 🚀 Quick Setup (5 minutes)

### Step 1: Access Nike.com
1. **Open your browser** and go to [nike.com](https://www.nike.com)
2. **Sign in** to your Nike account
3. **Important**: Make sure you're on `nike.com` (not `nike.com.cn`)

> **🌍 For users in China**: You may need to use a VPN to access the global Nike website.

### Step 2: Get Your Access Token
1. **Open Developer Tools**
   - Press `F12` (Windows/Linux) or `Cmd+Option+I` (Mac)
   - Or right-click → "Inspect Element"

2. **Navigate to Application Tab**
   - Click on the **"Application"** tab in developer tools
   - If you don't see it, click the `>>` arrow to find more tabs

3. **Find Local Storage**
   - In the left sidebar, expand **"Local Storage"**
   - Click on `https://www.nike.com`

4. **Copy Access Token**
   - Look for the key named `access_token`
   - Click on its value to select it
   - Copy the entire token (it's a long string starting with `eyJ...`)

### Step 3: Configure in Running Page
1. **Go to Data Sources**
   - Navigate to `/data-sources` in your Running Page
   - Click **"Add Data Source"**

2. **Select Nike Run Club**
   - Choose "Nike Run Club" from available sources
   - Select **"Access Token"** as authentication method

3. **Add Your Token**
   - Paste the access token you copied
   - Give your data source a name (e.g., "My Nike Activities")
   - Click **"Add Data Source"**

4. **Test Connection**
   - The system will automatically test your connection
   - You should see a success message

### Step 4: Start Syncing
1. **Initial Sync**
   - Click **"Sync"** to import your activities
   - First sync may take a few minutes for historical data

2. **Monitor Progress**
   - Watch the sync status in real-time
   - Check for any error messages

## 📱 Detailed Setup Instructions

### Method 1: Access Token (Recommended)

#### Why Access Token?
- ✅ **Easier to obtain** - No complex OAuth flow
- ✅ **More reliable** - Direct API access
- ✅ **Better for automation** - Suitable for scheduled syncs
- ✅ **Longer validity** - Tokens last longer

#### Step-by-Step with Screenshots

**Step 1: Sign in to Nike**
```
1. Go to https://www.nike.com
2. Click "Join/Sign In" in top right
3. Enter your Nike credentials
4. Make sure you see your profile/avatar
```

**Step 2: Open Developer Tools**
```
Chrome/Edge: F12 or Ctrl+Shift+I
Firefox: F12 or Ctrl+Shift+K
Safari: Cmd+Option+I (enable Developer menu first)
```

**Step 3: Navigate to Storage**
```
1. Click "Application" tab (Chrome/Edge)
   OR "Storage" tab (Firefox)
2. Expand "Local Storage" in left sidebar
3. Click on "https://www.nike.com"
```

**Step 4: Find and Copy Token**
```
1. Look for key: "access_token"
2. Click on the value field
3. Copy the entire token (Ctrl+C / Cmd+C)
4. Token should start with "eyJ" and be very long
```

**Step 5: Add to Running Page**
```
1. Go to your Running Page → Data Sources
2. Click "Add Data Source"
3. Select "Nike Run Club"
4. Choose "Access Token" method
5. Paste token in the text area
6. Click "Add Data Source"
```

### Method 2: Refresh Token (Legacy)

#### When to Use Refresh Token?
- 🔄 **Long-term automation** - For GitHub Actions
- 🔄 **Server environments** - When access token expires
- 🔄 **Advanced users** - Who understand OAuth flows

#### Getting Refresh Token
1. **Visit Nike Unite Login**
   ```
   https://unite.nike.com/s3/unite/mobile.html?androidSDKVersion=3.1.0&corsoverride=https%3A%2F%2Funite.nike.com&uxid=com.nike.sport.running.droid.3.8&backendEnvironment=identity&view=login&clientId=VhAeafEGJ6G8e9DxRUz8iE50CZ9MiJMG
   ```

2. **Monitor Network Requests**
   - Open F12 → Network tab
   - Filter by "XHR" requests
   - Sign in to your Nike account

3. **Capture Refresh Token**
   - Look for login API response
   - Find `refresh_token` in the JSON response
   - Copy the refresh token value

4. **Configure in Running Page**
   - Choose "Refresh Token" method
   - Paste your refresh token
   - Complete setup

## 🔧 Advanced Configuration

### Environment Variables
```env
# Nike-specific settings
NIKE_RATE_LIMIT=100
NIKE_TIMEOUT=30000
NIKE_RETRY_ATTEMPTS=3
NIKE_SYNC_HISTORICAL=true
```

### GitHub Actions Setup
```yaml
# .github/workflows/nike-sync.yml
name: Nike Run Club Sync
on:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Sync Nike Data
        env:
          NIKE_ACCESS_TOKEN: ${{ secrets.NIKE_ACCESS_TOKEN }}
        run: |
          curl -X POST ${{ secrets.SITE_URL }}/api/sync \
            -H "Content-Type: application/json" \
            -d '{"sources": ["nike"]}'
```

### Custom Sync Schedule
```javascript
// Custom sync frequency
const syncConfig = {
  nike: {
    interval: '4h',        // Every 4 hours
    retryAttempts: 3,      // Retry 3 times on failure
    batchSize: 50,         // Process 50 activities at once
    includePhotos: true,   // Download activity photos
    includeRoutes: true    // Include GPS route data
  }
}
```

## 📊 Data Mapping

### Nike → Running Page Format
```typescript
// Nike Activity Data
{
  id: "nike_activity_123",
  type: "run",
  start_time: "2024-01-15T08:00:00Z",
  distance_km: 5.2,
  active_duration_ms: 1800000,
  average_pace_per_km: 360,
  calories: 320,
  elevation_gain_m: 45,
  gps: {
    waypoints: [{latitude: 40.7128, longitude: -74.0060}]
  }
}

// Converted to Standard Format
{
  id: "5001",
  externalId: "nike_activity_123",
  name: "Morning Run",
  type: "Run",
  startDate: "2024-01-15T08:00:00Z",
  distance: 5200,        // meters
  movingTime: 1800,      // seconds
  averageSpeed: 2.89,    // m/s
  calories: 320,
  totalElevationGain: 45,
  source: "nike"
}
```

### Supported Data Fields
| Nike Field | Running Page Field | Notes |
|------------|-------------------|-------|
| `distance_km` | `distance` | Converted to meters |
| `active_duration_ms` | `movingTime` | Converted to seconds |
| `average_pace_per_km` | `averageSpeed` | Converted to m/s |
| `elevation_gain_m` | `totalElevationGain` | Direct mapping |
| `calories` | `calories` | Direct mapping |
| `gps.waypoints` | `summaryPolyline` | Encoded polyline |
| `heart_rate.average` | `averageHeartrate` | If available |
| `photos` | Activity photos | Preserved |

## 🐛 Troubleshooting

### Common Issues

#### "Authentication Failed"
**Symptoms**: 
- Error message: "Failed to connect to Nike"
- Status shows "error" in data sources

**Solutions**:
1. **Check Nike Website Access**
   ```bash
   # Test if you can access Nike.com
   curl -I https://www.nike.com
   ```

2. **Verify Token Format**
   - Token should start with `eyJ`
   - Should be 500+ characters long
   - No extra spaces or characters

3. **Get Fresh Token**
   - Sign out and sign back in to Nike.com
   - Get a new access token
   - Update in Running Page

4. **VPN Issues (China Users)**
   - Use a reliable VPN
   - Ensure you're accessing nike.com (not .cn)
   - Try different VPN servers

#### "No Activities Found"
**Symptoms**:
- Sync completes but no activities imported
- Activity count shows 0

**Solutions**:
1. **Check Nike Run Club App**
   - Verify you have activities in the app
   - Ensure activities are not private
   - Check activity date range

2. **Privacy Settings**
   - Open Nike Run Club app
   - Go to Profile → Privacy Settings
   - Ensure activities are not set to "Only Me"

3. **Activity Types**
   - Nike integration supports: Run, Walk, Jog
   - Other activity types may not be imported

#### "Sync Timeout"
**Symptoms**:
- Sync starts but never completes
- Timeout error messages

**Solutions**:
1. **Reduce Batch Size**
   ```javascript
   // Sync fewer activities at once
   const config = { batchSize: 25 }
   ```

2. **Check Internet Connection**
   - Ensure stable internet connection
   - Test with manual sync first

3. **Nike API Status**
   - Check if Nike's API is experiencing issues
   - Try again later if there are service problems

#### "Duplicate Activities"
**Symptoms**:
- Same activity appears multiple times
- Activities from multiple sources overlap

**Solutions**:
1. **Enable Deduplication**
   ```javascript
   // In data source settings
   const config = {
     deduplication: true,
     duplicateThreshold: 300  // 5 minutes
   }
   ```

2. **Set Source Priority**
   - Choose which source takes priority
   - Nike vs Strava vs other sources

3. **Manual Cleanup**
   - Review duplicate activities
   - Delete unwanted duplicates

### Debug Tools

#### API Testing
```bash
# Test Nike API connection
curl -X GET "https://api.nike.com/sport/v3/me/profile" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

# Test Running Page Nike integration
curl -X POST "https://your-domain.com/api/sync" \
  -H "Content-Type: application/json" \
  -d '{"sources": ["nike"]}'
```

#### Browser Console Debug
```javascript
// Check Nike token in browser
localStorage.getItem('access_token')

// Test Nike API directly
fetch('https://api.nike.com/sport/v3/me/profile', {
  headers: {
    'Authorization': 'Bearer ' + localStorage.getItem('access_token')
  }
}).then(r => r.json()).then(console.log)

// Monitor Running Page sync
fetch('/api/data-sources').then(r => r.json()).then(console.log)
```

## 📈 Best Practices

### Setup Recommendations
1. **Start Small** - Test with a few activities first
2. **Monitor Closely** - Watch first few syncs carefully
3. **Backup Data** - Export existing data before setup
4. **Document Tokens** - Keep tokens secure but accessible

### Sync Optimization
1. **Optimal Timing** - Sync during off-peak hours
2. **Incremental Sync** - Only sync new activities
3. **Error Monitoring** - Set up alerts for sync failures
4. **Rate Limiting** - Respect Nike's API limits

### Data Quality
1. **Activity Naming** - Use consistent naming across platforms
2. **Privacy Settings** - Configure appropriate privacy levels
3. **GPS Accuracy** - Ensure GPS is enabled for route tracking
4. **Heart Rate Data** - Connect heart rate devices for better metrics

## 🔮 Advanced Features

### Planned Enhancements
- **Photo Sync** - Download and display activity photos
- **Social Data** - Import likes, comments, and kudos
- **Route Planning** - Use Nike routes for planning
- **Challenges** - Import Nike challenge participation
- **Training Plans** - Sync Nike training programs

### Custom Integrations
```typescript
// Custom Nike data processor
class CustomNikeProcessor extends NikeDataSource {
  async processActivity(activity: NikeActivity) {
    // Custom processing logic
    const enhanced = await this.enhanceWithWeather(activity)
    return this.addCustomMetrics(enhanced)
  }
}
```

---

**Need help with Nike Run Club setup?**
- 🐛 [Report Nike Issues](https://github.com/oiahoon/running2.0/issues/new?labels=nike,integration)
- 💬 [Nike Setup Discussion](https://github.com/oiahoon/running2.0/discussions)
- 📧 [Email Support](mailto:4296411@qq.com)

**Nike Run Club integration brings your running data together with powerful analytics and beautiful visualizations!** 🏃‍♂️✨
