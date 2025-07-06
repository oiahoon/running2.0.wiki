# Multi-Platform Data Integration Guide 🔄

Running Page 2.0 supports multiple data sources, allowing you to aggregate activities from various fitness platforms into a unified dashboard.

## 🎯 Overview

### What's New in 2.0
- **Multiple Data Sources** - Connect Nike Run Club, Garmin, Keep, and more
- **Unified Dashboard** - All your activities in one place
- **Smart Sync** - Automatic data synchronization across platforms
- **No Vendor Lock-in** - Your data, your choice

### Supported Platforms

| Platform | Status | Activities | Auth Method | Setup Time |
|----------|--------|------------|-------------|------------|
| **Strava** | ✅ Active | All types | OAuth2 | Already configured |
| **Nike Run Club** | 🚧 Beta | Run, Walk | Access Token | 5 minutes |
| **Garmin Connect** | 🔄 Coming Soon | All types | Secret String | 10 minutes |
| **Keep (咕咚)** | 🔄 Coming Soon | All types | Credentials | 5 minutes |
| **GPX Files** | 🔄 Coming Soon | GPS activities | File Upload | 2 minutes |

## 🚀 Quick Start

### Step 1: Access Data Sources
1. Navigate to **Data Sources** in the sidebar
2. You'll see two tabs:
   - **Configured Sources** - Your active integrations
   - **Available Sources** - Platforms you can add

### Step 2: Add Your First Data Source
1. Click **"Add Data Source"** button
2. Choose from available platforms
3. Follow the setup instructions
4. Test the connection
5. Start syncing!

## 📱 Platform-Specific Setup

### Nike Run Club Setup

#### Method 1: Access Token (Recommended)
1. **Sign in to Nike.com**
   - Go to [nike.com](https://www.nike.com)
   - Make sure you're signed in to your account

2. **Get Access Token**
   - Open browser developer tools (F12)
   - Go to **Application** tab
   - Navigate to **Local Storage** → `https://www.nike.com`
   - Find and copy the `access_token` value

3. **Configure in Running Page**
   - Go to Data Sources page
   - Click "Add Data Source"
   - Select "Nike Run Club"
   - Choose "Access Token" method
   - Paste your token
   - Click "Add Data Source"

#### Method 2: Refresh Token (Legacy)
1. **Get Refresh Token**
   - Visit [Nike Unite Login](https://unite.nike.com/s3/unite/mobile.html?androidSDKVersion=3.1.0&corsoverride=https%3A%2F%2Funite.nike.com&uxid=com.nike.sport.running.droid.3.8&backendEnvironment=identity&view=login&clientId=VhAeafEGJ6G8e9DxRUz8iE50CZ9MiJMG)
   - Open F12 → XHR tab
   - Login and capture the `refresh_token` from login API

2. **Configure**
   - Choose "Refresh Token" method
   - Paste your refresh token
   - Complete setup

### Garmin Connect Setup (Coming Soon)

#### Global Version
1. **Get Secret String**
   ```bash
   python run_page/get_garmin_secret.py your_email your_password
   ```

2. **Configure**
   - Copy the secret string output
   - Add to Data Sources configuration
   - Enable sync

#### China Version
1. **Get CN Secret String**
   ```bash
   python run_page/get_garmin_secret.py your_email your_password --is-cn
   ```

2. **Configure**
   - Use the CN-specific secret
   - Enable China region settings

### Keep (咕咚) Setup (Coming Soon)

1. **Credentials Method**
   - Phone number and password
   - SMS verification support
   - Automatic token refresh

2. **Configuration**
   - Enter phone number
   - Enter password
   - Verify SMS code
   - Complete setup

## 🔄 Sync Management

### Automatic Sync
- **Schedule**: Every 6 hours by default
- **Incremental**: Only new activities are synced
- **Smart Detection**: Avoids duplicate activities
- **Error Recovery**: Automatic retry on failures

### Manual Sync
1. **Sync All Sources**
   - Click "Sync All" button
   - Monitor progress in real-time
   - View detailed results

2. **Sync Specific Source**
   - Go to configured source card
   - Click "Sync" button
   - Check sync status

### Sync Status Monitoring
- **Last Sync Time** - When data was last updated
- **Activity Count** - Number of activities processed
- **Success Rate** - Sync reliability percentage
- **Error Messages** - Detailed error information

## 📊 Data Management

### Activity Deduplication
- **Smart Detection** - Identifies duplicate activities across platforms
- **Source Priority** - Configurable priority for conflicting data
- **Manual Review** - Option to review potential duplicates

### Data Quality
- **Validation** - Automatic data validation and cleanup
- **Normalization** - Consistent data format across sources
- **Enrichment** - Additional data from multiple sources

### Privacy & Security
- **Token Encryption** - All authentication tokens encrypted
- **Local Storage** - Data stored locally in your database
- **Access Control** - You control what data is synced

## 🛠️ Advanced Configuration

### Environment Variables

```env
# Multi-platform sync settings
ENABLE_MULTI_PLATFORM=true
SYNC_INTERVAL_HOURS=6
MAX_CONCURRENT_SYNCS=3

# Platform-specific settings
NIKE_RATE_LIMIT=100
GARMIN_TIMEOUT=30000
KEEP_REGION=cn
```

### Custom Sync Schedules

```yaml
# .github/workflows/multi-sync.yml
name: Multi-Platform Sync
on:
  schedule:
    - cron: '0 */6 * * *'  # Every 6 hours
  workflow_dispatch:       # Manual trigger

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Sync All Platforms
        run: |
          curl -X POST ${{ secrets.SITE_URL }}/api/sync
```

### Database Schema
```sql
-- Data sources configuration
CREATE TABLE data_sources (
  id INTEGER PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  type VARCHAR(20) NOT NULL,
  config JSON,
  last_sync DATETIME,
  status VARCHAR(20) DEFAULT 'active'
);

-- Activity source mapping
CREATE TABLE activity_sources (
  activity_id INTEGER,
  source_id INTEGER,
  external_id VARCHAR(100),
  sync_status VARCHAR(20) DEFAULT 'synced'
);
```

## 🐛 Troubleshooting

### Common Issues

#### Nike Run Club Issues
**Problem**: "Authentication failed"
**Solution**: 
1. Ensure you're signed in to nike.com (not nike.com.cn)
2. Use a VPN if in mainland China
3. Get a fresh access token
4. Check token format (should be a long JWT string)

**Problem**: "No activities found"
**Solution**:
1. Verify you have activities in Nike Run Club app
2. Check privacy settings in Nike app
3. Ensure activities are not set to private

#### Sync Issues
**Problem**: "Sync failed" or "Connection timeout"
**Solution**:
1. Check internet connection
2. Verify authentication tokens are valid
3. Check platform API status
4. Try manual sync for specific source

**Problem**: "Duplicate activities"
**Solution**:
1. Enable deduplication in settings
2. Set source priority preferences
3. Manually review and merge duplicates

### Debug Tools

#### API Testing
```bash
# Test data source connection
curl -X GET "https://your-domain.com/api/data-sources"

# Test sync operation
curl -X POST "https://your-domain.com/api/sync" \
  -H "Content-Type: application/json" \
  -d '{"sources": ["nike_123"]}'

# Check sync status
curl -X GET "https://your-domain.com/api/sync/status"
```

#### Browser Console
```javascript
// Check data source status
fetch('/api/data-sources').then(r => r.json()).then(console.log)

// Monitor sync progress
fetch('/api/sync', {method: 'POST'}).then(r => r.json()).then(console.log)

// View cache statistics
fetch('/api/cache/stats').then(r => r.json()).then(console.log)
```

## 📈 Best Practices

### Setup Recommendations
1. **Start with one platform** - Add sources gradually
2. **Test thoroughly** - Verify data accuracy before full sync
3. **Monitor regularly** - Check sync status weekly
4. **Backup data** - Export data periodically

### Performance Optimization
1. **Sync scheduling** - Avoid peak hours for better performance
2. **Rate limiting** - Respect platform API limits
3. **Incremental sync** - Only sync new data to save resources
4. **Error handling** - Set up alerts for sync failures

### Data Quality
1. **Source priority** - Set preferred source for each data type
2. **Validation rules** - Configure data validation preferences
3. **Duplicate handling** - Choose automatic or manual deduplication
4. **Privacy settings** - Configure what data to sync

## 🔮 Coming Soon

### Planned Features
- **Apple Health Integration** - iOS HealthKit support
- **Google Fit Integration** - Android health data
- **Suunto Connect** - Professional sports watches
- **Coros Integration** - Advanced running metrics
- **File Import** - Bulk GPX/TCX/FIT file import
- **Data Export** - Export to other platforms

### Advanced Analytics
- **Cross-platform insights** - Compare data across sources
- **Data correlation** - Find patterns across platforms
- **Performance trends** - Multi-source trend analysis
- **Health metrics** - Comprehensive health tracking

## 💡 Tips & Tricks

### Maximizing Data Quality
1. **Use GPS-enabled activities** for best map visualization
2. **Enable heart rate data** for detailed analytics
3. **Add activity descriptions** for better categorization
4. **Use consistent activity naming** across platforms

### Sync Optimization
1. **Sync during off-peak hours** for better performance
2. **Monitor API rate limits** to avoid throttling
3. **Use incremental sync** to reduce processing time
4. **Set up monitoring alerts** for sync failures

### Privacy & Security
1. **Review data sharing settings** on each platform
2. **Use strong authentication** (2FA when available)
3. **Regularly rotate tokens** for security
4. **Monitor access logs** for suspicious activity

---

**Need help?** 
- 🐛 [Report Issues](https://github.com/oiahoon/running2.0/issues)
- 💬 [Ask Questions](https://github.com/oiahoon/running2.0/discussions)
- 📧 [Email Support](mailto:4296411@qq.com)

**Multi-platform data integration makes Running Page 2.0 the most comprehensive running data platform available!** 🏃‍♂️✨
