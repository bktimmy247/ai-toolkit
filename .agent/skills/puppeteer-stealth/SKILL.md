---
name: puppeteer-stealth
description: Puppeteer-core API patterns for browser automation, fingerprint spoofing, CDP commands, and stealth evasion. Use when working with browser.service.ts, launching Chrome, applying fingerprints, or managing pages/tabs.
---

# Puppeteer Stealth & API Patterns

> **When to use**: Any work involving `browser.service.ts`, `fingerprint.service.ts`, Chrome launch arguments, CDP sessions, page management, or anti-detection evasion.

---

## 1. Launch Configuration

### Critical Launch Arguments
```typescript
const args: string[] = [
  '--no-first-run',
  '--no-default-browser-check',
  '--disable-infobars',
  '--disable-blink-features=AutomationControlled', // Hides navigator.webdriver natively
  '--disable-dev-shm-usage',
  '--disable-popup-blocking',
  '--disable-session-crashed-bubble',
  '--enable-features=NetworkService,NetworkServiceInProcess',
  // CRITICAL: Combine ALL --disable-features into ONE argument. Chrome ignores duplicates.
  '--disable-features=CalculateNativeWinOcclusion,SessionRestore,AudioServiceOutOfProcess,MediaRouter,RendererCodeIntegrity,ChromeWhatsNewUI',
  '--disable-background-networking',
  '--disable-sync',
  '--disable-default-apps',
  '--disable-translate',
  '--disable-component-update',
]
```

### Anti-Detection Rules
| Flag | Effect | Detection Risk |
|------|--------|---------------|
| `--no-sandbox` | Removes sandbox | ⚠️ **HIGH** — Shows yellow banner, alters window geometry |
| `--test-type` | Bypasses cert checks | 🚨 **CRITICAL** — Google blocks login immediately |
| `--disable-blink-features=AutomationControlled` | Hides `navigator.webdriver` at C++ level | ✅ **SAFE** — No JS trace |
| `--enable-automation` | Puppeteer default flag | 🚨 Must be in `ignoreDefaultArgs` |

### Proper Launch Pattern
```typescript
const browser = await puppeteer.launch({
  executablePath: chromePath,
  headless: false,
  userDataDir: profileDataDir,
  args: launchArgs,
  env: { ...process.env, TZ: timezone }, // Inject timezone
  defaultViewport: null,
  ignoreDefaultArgs: ['--enable-automation'] // Remove automation flag
})
```

---

## 2. CDP Session Patterns

### Creating a CDP Session
```typescript
const client = await page.createCDPSession()
```

### User-Agent Override via CDP
```typescript
await client.send('Network.setUserAgentOverride', {
  userAgent: spoofedUA,
  acceptLanguage: 'en-US,en;q=0.9',
  platform: 'Win32',
  userAgentMetadata: {
    brands: [
      { brand: 'Google Chrome', version: chromeVersion.split('.')[0] },
      { brand: 'Not-A.Brand', version: '8' },
      { brand: 'Chromium', version: chromeVersion.split('.')[0] }
    ],
    fullVersionList: [
      { brand: 'Google Chrome', version: chromeVersion },
      { brand: 'Not-A.Brand', version: '8.0.0.0' },
      { brand: 'Chromium', version: chromeVersion }
    ],
    fullVersion: chromeVersion,
    platform: 'Windows',
    platformVersion: '15.0.0',
    architecture: 'x86',
    model: '',
    mobile: false,
    bitness: '64'
  }
})
```

### Timezone Override
```typescript
await client.send('Emulation.setTimezoneOverride', { timezoneId: 'Asia/Ho_Chi_Minh' })
```

### Geolocation Override
```typescript
await client.send('Emulation.setGeolocationOverride', {
  latitude: 21.0285,
  longitude: 105.8542,
  accuracy: 100
})
```

### Inject Script Before Page Load (Critical for Fingerprinting)
```typescript
await client.send('Page.addScriptToEvaluateOnNewDocument', {
  source: `(function() { /* fingerprint script */ })();`
})
```

### Window Bounds via CDP
```typescript
const { windowId } = await client.send('Browser.getWindowForTarget')
await client.send('Browser.setWindowBounds', {
  windowId,
  bounds: { width: 1920, height: 1080, windowState: 'normal' }
})
```

---

## 3. Page Management

### Get All Pages
```typescript
const pages = await browser.pages()
// pages[0] is usually the initial about:blank
```

### Listen for New Pages/Tabs
```typescript
browser.on('targetcreated', async (target) => {
  const page = await target.page()
  if (page) {
    // Apply fingerprint to new page
    await applyFingerprintToPage(page, fingerprint, profileId)
  }
})
```

### Navigate Safely
```typescript
await page.goto('https://example.com', {
  waitUntil: 'domcontentloaded', // Faster than 'networkidle0'
  timeout: 30000
}).catch(() => {})
```

### Close Extraneous Pages
```typescript
// Chrome sometimes opens extra about:blank pages on first launch
if (pages.length > 1) {
  for (let i = 1; i < pages.length; i++) {
    await pages[i].close().catch(() => {})
  }
}
```

---

## 4. navigator.webdriver Evasion

### ❌ WRONG — Detectable by Google Botguard
```typescript
// Google's botguard.js detects this because toString() doesn't return [native code]
delete navigator.webdriver;
Object.defineProperty(navigator, 'webdriver', {
  get: () => false // DETECTABLE
});
```

### ✅ CORRECT — Native C++ Level
```typescript
// Use launch flag only:
'--disable-blink-features=AutomationControlled'
// And remove Puppeteer's default:
ignoreDefaultArgs: ['--enable-automation']
// No JS injection needed. navigator.webdriver will be undefined natively.
```

---

## 5. Fingerprint Injection Order

1. **Launch** with correct args (no `--test-type`, no `--no-sandbox`)
2. **CDP Session** → `Network.setUserAgentOverride` with full `userAgentMetadata`
3. **CDP Session** → `Emulation.setTimezoneOverride`
4. **CDP Session** → `Emulation.setGeolocationOverride`
5. **CDP Session** → `Page.addScriptToEvaluateOnNewDocument` (canvas, webgl, audio noise)
6. **page.evaluateOnNewDocument()** → Full fingerprint script
7. **page.evaluate()** → Same script for already-loaded pages
8. **Navigate** to target URL

---

## 6. Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Multiple `--disable-features` flags | Chrome only reads the LAST one. Combine into single comma-separated value |
| `--no-sandbox` yellow banner | Remove it entirely. Let Chrome run with sandbox. Banner alters viewport height |
| JS webdriver override detected | Don't use JS. Use `--disable-blink-features=AutomationControlled` |
| `--test-type` flag | Never use. Google blocks login immediately |
| Session restore opens old tabs | Delete `Sessions/` directory + set `exit_type: 'Normal'` in Preferences before launch |
| Double window on first launch | Use mutex lock. Close extra `about:blank` pages from `browser.pages()` |
| `evaluateOnNewDocument` timing | Must call BEFORE any navigation. Use CDP `Page.addScriptToEvaluateOnNewDocument` for earliest injection |

---

## 7. Proxy Authentication

```typescript
// For HTTP/SOCKS5 proxies with credentials
await page.authenticate({
  username: proxy.username,
  password: proxy.password
})

// Apply to future pages too
browser.on('targetcreated', async (target) => {
  const page = await target.page()
  if (page) {
    await page.authenticate({ username, password })
  }
})
```

---

## 8. Cookie Management

### Export Cookies
```typescript
const client = await page.createCDPSession()
const { cookies } = await client.send('Network.getAllCookies')
```

### Import Cookies
```typescript
await client.send('Network.setCookies', { cookies: cookieArray })
```

---

## 9. AccGrow-Specific Patterns

### Mutex Lock for Launch (Prevent Double Window)
```typescript
let globalLaunchMutex = false

async function launchBrowser(profileId: string) {
  if (globalLaunchMutex || launchingBrowsers.has(profileId)) {
    return { success: false, error: 'Already launching' }
  }
  globalLaunchMutex = true
  try {
    // ... launch logic
  } finally {
    globalLaunchMutex = false
  }
}
```

### Font Spoofing via CSS (Not JS)
```typescript
// Inject @font-face CSS to remap fonts — undetectable by IPhey
const css = testFonts
  .filter((_, i) => (seed + hash(font)) % 3 === 0)
  .map(font => `@font-face { font-family: "${font}"; src: local("monospace"); }`)
  .join('\n')
// Inject via <style> tag in <head>
```
