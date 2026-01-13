Here's a cleaner version:

---

# Setting Up ytmusicapi

ytmusicapi supports two authentication methods: **OAuth** and **Browser Authentication** (via cookies).

> **Note:** As of January 2025, OAuth authentication has known issues. This guide covers the browser authentication method, which is more reliable.

## Browser Authentication Setup

This method extracts authentication cookies from your browser session. Cookies typically remain valid for one year.

### Step 1: Extract Request Headers

1. Open [[music.youtube.com](https://music.youtube.com/)](https://music.youtube.com) in your browser
2. Open Developer Tools (`F12` or `Cmd+Shift+I` on Mac)
3. Navigate to the **Network** tab
4. Perform any search in YouTube Music (e.g., type anything in the search bar)
5. In the Network tab, filter by `search` or look for a request named `search?query=...`
6. Click on the request and open the **Headers** section
7. Under **Request Headers**, copy everything from `Accept: */*` through `X-Youtube-Client-Version: x.xxxxxxxx.xx.xx`

### Step 2: Generate browser.json

Run one of the following commands in your project directory:

**macOS (using clipboard):**
```bash
pbpaste | ytmusicapi browser
```

**With uv:**
```bash
pbpaste | uv run ytmusicapi browser
```

**Other platforms:**
```bash
ytmusicapi browser
```
Then paste the copied headers when prompted.

This generates a `browser.json` file in your current directory, which ytmusicapi uses for authentication.
