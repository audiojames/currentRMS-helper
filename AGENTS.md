# CurrentRMS Helper - Claude Instructions

## Project Overview
This is a Chrome/browser extension (Manifest V3) that enhances the CurrentRMS web interface with additional functionality focused on warehouse operations, barcode scanning, and quality-of-life improvements.

## Project Structure
```
CRMS Extension/
├── manifest.json           # Extension manifest (v3)
├── control.html           # Settings popup interface
├── popup.js              # Settings popup logic
├── service-worker.js     # Background service worker
├── scripts/
│   ├── content.js        # Main content script
│   ├── addtab.js         # Recent tab functionality
│   ├── injected.js       # Injected page scripts
│   ├── cost-injected.js  # Cost view injected scripts
│   ├── detail-header-injected.js
│   ├── order-header-injected.js
│   ├── [various page-specific scripts]
├── sounds/               # Audio feedback files
└── images/              # Extension icons
```
## Reference Pages
In the "example_pages" directory, there are complete html saves from chrome of where the chrome extension will be used. use these as a reference to know what the extension will be working with.

## Key Technologies
- **Manifest Version**: 3
- **Permissions**: activeTab, tabs, scripting, ttsEngine, storage, unlimitedStorage, tts
- **Host Permissions**: https://api.current-rms.com/*
- **Target Site**: https://*.current-rms.com/*

## Important Coding Guidelines

### 1. Content Script Architecture
- Different content scripts are injected based on URL patterns (see manifest.json)
- Main content script: `scripts/content.js`
- Page-specific scripts handle different CurrentRMS views
- Use `chrome.storage.local` for storing data (API keys, cached data, settings)

### 2. API Integration
- CurrentRMS API: https://api.current-rms.com
- API key stored locally via `chrome.storage.local`
- Local caching of product and stock data to reduce API calls
- API rate limiting considerations
- Cached data auto-refreshes every hour
- Opportunity data cached for 1 week

### 3. Barcode Scanning Features
Special barcodes the system recognizes:
- `*freescan*` - Toggle free scan mode
- `*container*` - Set/clear container for allocation
- `*revert*` - Revert item status by one step
- `*remove*` - Remove asset completely regardless of status
- `*allocate*` and `*bookout*` - Change scanning mode
- `*%5%90210*` - Bulk quantity format (quantity in % symbols)

### 4. Audio Feedback
- Extension uses custom sounds for different scan results
- Sounds stored in `sounds/` directory
- Text-to-speech for specific notifications (inspection warnings, error details)
- Respect user's sound settings from extension popup

### 5. Storage Strategy
- Use `chrome.storage.local` for persistent data
- Store API responses locally to improve performance
- Auto-cleanup of old data (opportunities not accessed in 1 week)
- Settings are stored per-user

### 6. CurrentRMS Page Types
The extension handles these main page types:
- Detail View (item allocation/scanning)
- Order View (opportunity overview)
- Cost View (cost analysis)
- Product Pages (inventory)
- Global Search
- Serialised Containers
- Purchase Orders
- Projects

### 7. Style Overrides
- `style.css` - Main styles
- `scrapestyle.css` - Scraping-related styles
- Use CSS overrides carefully to avoid conflicts with CurrentRMS updates
- Sticky buttons and improved layouts

### 8. Key Features to Maintain

#### Scanning Features
- Auto-focus back to scan input after actions
- Toast messages with timestamps
- Visual and audio feedback
- Quarantine blocking (configurable)
- Container scanning and management

#### UI Enhancements
- Recent tab menu (last 10 opportunities)
- Availability numbers in Order View
- Warehouse notes editing
- Description editing in Order View
- Filter buttons (Shortages Only, Bulk Only, etc.)
- Container weights sidebar

#### API-Dependent Features
- Product Inspector (magnifying glass)
- Availability scraping
- Global asset shortcut
- Quarantine checking

### 9. Development Best Practices

#### When Adding Features
- Test with and without API key configured
- Consider API rate limiting
- Provide visual and audio feedback for user actions
- Use toast messages for notifications
- Handle errors gracefully
- Consider impact on page load performance

#### When Modifying Existing Code
- Maintain backward compatibility with stored settings
- Update version number in manifest.json
- Document changes in README.md changelog
- Test across different CurrentRMS page types
- Verify doesn't break existing workflows

#### Code Style
- Use descriptive variable names
- Comment complex logic
- Keep functions focused and modular
- Handle edge cases (no API key, slow network, etc.)
- Clean up event listeners to prevent memory leaks

### 10. Testing Considerations
- Test with different CurrentRMS workflows (allocate, prepare, book out, check in)
- Verify barcode scanning scenarios
- Check API caching behavior
- Test with and without permissions
- Verify sound playback
- Test on different screen sizes
- Check container nesting edge cases
- Test with multiple opportunities

### 11. Common Gotchas
- Chrome autoplay restrictions for sounds (require user interaction first)
- API response time can be slow
- CurrentRMS may update their DOM structure, breaking selectors
- Circular container nesting is possible and needs special handling
- jQuery conflicts with CurrentRMS's own jQuery
- Toast message timing and stacking

### 12. Version Management
Current version: 2.0.13
- Update manifest.json version field
- Document changes in README.md under "New Features" section
- Follow semantic versioning pattern

### 13. User Settings (Configurable via Popup)
- API subdomain and key
- Mark as Prepared by default
- Allocate by default (jump to Allocate tab)
- Block quarantined allocations
- Auto book out nested containers
- Error message timeout
- Inspection alert level (Full/Short/Off)
- Show collapsed item totals
- Disable Delete from Detail View
- Sound toggle

### 14. Important Notes
- This is a personal side project, not affiliated with InspHire Ltd or CurrentRMS
- Use at own risk disclaimer
- API keys stored locally but not encrypted
- Extension tested primarily in Chrome, but works in Opera, Kiwi Browser, etc.

## File Reading Priority
When investigating issues or adding features:
1. Read relevant page-specific script first (e.g., `scripts/content.js` for Detail View)
2. Check `manifest.json` for permissions and script mappings
3. Review `service-worker.js` for background processes
4. Check injected scripts if DOM manipulation is involved
5. Review storage usage patterns

## Common Tasks

### Adding a New Feature
1. Identify which CurrentRMS page(s) it affects
2. Locate or create appropriate content script
3. Consider if API access needed
4. Add user settings if configurable
5. Implement visual/audio feedback
6. Update manifest version
7. Document in README.md

### Fixing a Bug
1. Identify affected page type
2. Check if related to CurrentRMS DOM changes
3. Review error handling and edge cases
4. Test with different user settings
5. Verify API caching if relevant

### Debugging
- Check browser console for errors
- Verify API responses in Network tab
- Check chrome.storage.local contents
- Test with fresh install (clear stored data)
- Verify permissions are granted
