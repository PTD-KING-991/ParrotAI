# <img src="exact_parrot_logo_text.png" alt="PARROT.ai" height="60">

PARROT.ai is a local web application that gives you **unlimited, 100% free AI image generation**. It does this by acting as a smart, automated proxy for powerful public image generators (like Perchance). 

Instead of paying for expensive monthly subscriptions or dealing with advertisements and warning pop-ups on public sites, PARROT.ai handles everything in the background and presents it inside a premium, dark-themed (Sage-Mint Obsidian) studio dashboard.

---

## 🌟 Core Features

*   **100% Free & Unlimited:** No credit limits, tokens, daily caps, or account registrations. You can generate as many images as you like.
*   **Website Proxy Automation:** It runs a real Google Chrome browser in the background, routes prompts through public generation sites, and brings the images back.
*   **Automatic Warning Bypass:** A background script automatically ticks "18+" boxes, dismisses NSFW filter pop-ups, and clicks "Agree" so your creative process is never interrupted.
*   **Real-time Image Streaming:** Images are scraped and streamed to your dashboard (via Server-Sent Events) one-by-one the exact second they finish rendering.
*   **Local Auto-Saving:** Every image you create is automatically saved as a high-quality PNG file in a local folder called `gens/`.
*   **Parameter History Gallery:** Stores your past prompts, seeds, styles, and dimensions. You can filter mature content, download individual files, or click a button to load old settings back into your generation deck.
*   **Prompt Enhancer:** Built-in helpers to instantly append professional photographic descriptors and negative prompts (things to avoid, like deformities or blurriness).
*   **Self-Healing Network:** Automatically pauses generation if your internet connection drops, enters a retry loop, and recovers once the connection is restored.

---

## ⚙️ How It Works (Behind the Scenes)

PARROT.ai uses a **Split Browser Proxy Automation Architecture**. Instead of direct API requests, it translates actions on your local dashboard into actions inside a hidden browser.

```
                      ┌────────────────────────────────┐
                      │      Sage-Mint Dashboard       │ (Local browser UI)
                      └───────────────┬────────────────┘
                                      │ SSE Image Stream (Real-Time)
                      ┌───────────────▼────────────────┐
                      │    FastAPI Backend Server      │ (app.py)
                      └───────────────┬────────────────┘
                                      │ DrissionPage Driver (Chrome Control)
               ┌──────────────────────┴──────────────────────┐
               ▼                                             ▼
  ┌───────────────────────────┐                 ┌───────────────────────────┐
  │     Primary Main Tab      │ (Locked)        │    Temporary Extra Tab    │ (Spawned on-demand)
  │ Warmed-up on startup to   │                 │ Opens if main tab is busy.│
  │ handle single runs.       │                 │ Closes immediately after. │
  └───────────────────────────┘                 └───────────────────────────┘
```

1.  **Warm-up:** When the backend server boots, it launches a hidden Google Chrome instance off-screen (to avoid cluttering your desktop) and prepares a primary generation tab.
2.  **React Value Injection:** Standard automation tools fail because Perchance is built on React. PARROT.ai bypasses this by getting the native browser property setters to force input and change events, syncing your settings with React's state.
3.  **Concurrency (Tab Pool):** If you request a new batch of images while the main tab is working, the backend automatically spawns temporary browser tabs (up to 5 total) in the background and closes them when done.
4.  **Instant Scraper:** The server polls the background page for new `<img>` or `<canvas>` elements, converts them to Base64 code, and yields them down a stream back to the UI.

---

## 🛠️ Technology Stack

*   **Backend:** Python, FastAPI, Uvicorn
*   **Browser Control:** DrissionPage and Chrome, with optional noVNC access for manual verification on headless Linux hosts
*   **Frontend:** HTML5, Vanilla CSS3 (Obsidian Mint theme), Vanilla JavaScript (ES6)
*   **Storage:** Browser Local Storage (keeps history lists persistent without a database)

---

## 🚀 Getting Started

### Prerequisites
*   [Python 3.10+](https://www.python.org/) installed on your system.
*   [Google Chrome](https://www.google.com/chrome/) browser installed.

### Installation & Run

1.  Clone or download this project folder to your local machine.
2.  Open your terminal in the project directory and install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Start the local backend server:
    ```bash
    python -u app.py
    ```
    The server uses port `8000` by default. Set `PORT` to override it.
4.  Open your web browser and navigate to:
    ```
    http://localhost:8000
    ```

Once the loading overlay disappears (which means the background Chrome tab has successfully warmed up), you are ready to generate images!

### Manual verification in Codespaces or headless Linux

Install the virtual-display and noVNC tools:

```bash
sudo apt-get install -y xvfb x11vnc novnc websockify
```

On headless Linux, the app starts a virtual desktop and exposes its noVNC browser on port `6080`. In Codespaces, start the app with `python -u app.py` and leave that terminal running. Forward both port `8000` (the dashboard) and port `6080` (the verification browser), and keep both ports **Private**. Open the dashboard while signed in to the GitHub account that owns the Codespace.

When a provider requests verification, click **Open verification browser** in the dashboard, complete the provider's prompt in the remote browser, and retry image creation. If no verification button appears, check the dashboard's verification notice and confirm that port `6080` is forwarded and private. Some providers may reject hosted or automated browser sessions; PARROT.ai cannot override provider restrictions, so use a provider-supported session if verification continues to fail.

## Deploy from GitHub to Railway

The repository includes a Dockerfile and Railway configuration. To deploy it by providing the repository:

1. Push the project to a GitHub repository accessible to your Railway account.
2. In Railway, create a project and choose **Deploy from GitHub repo**.
3. Connect GitHub if prompted, then select the ParrotAI repository. Railway builds the repository's Dockerfile and assigns the service's public URL.
4. In the service's **Settings → Networking**, generate a domain if Railway has not generated one automatically.

No fixed `PORT` variable is needed; the container binds to Railway's assigned port. The same app can be run in Codespaces with `python -u app.py`, where it defaults to port `8000`; keep the process running and forward port `8000` privately to open the dashboard. For provider verification in Codespaces, also forward port `6080` privately as described above.

By default, Railway runs Chrome headlessly. If the image provider requires human verification, you can optionally enable a protected remote desktop:

1. In Railway **Variables**, set `PARROT_ENABLE_REMOTE_DESKTOP=true`.
2. Set `PARROT_REMOTE_DESKTOP_PASSWORD` to a unique secret of at least 20 characters. Do not commit or share this password.
3. Redeploy. In PARROT.ai, click **Open verification browser** and sign in with username `parrot` and the password you set. Complete the provider's challenge, then retry image creation.

The remote desktop is proxied through the Railway app and requires HTTP Basic authentication plus a signed, short-lived cookie; the VNC and noVNC ports remain private. Completing a provider challenge may not be sufficient: the image provider can still reject Railway's browser session or hosting traffic. If that continues, use a provider-supported session; this feature does not bypass provider checks. Generated files under `gens/` are not included in the Docker image; Railway's filesystem is ephemeral, so attach a persistent volume at `/app/gens` if generated images need to survive redeployments.

On Railway, do **not** open the app on port `6080` or add `:6080` to its public URL. That port is private by design. Open the app's normal HTTPS domain and click **Open verification browser**, or use the same domain at `/verification/vnc.html?autoconnect=1&resize=scale&path=verification/ws`. Enter username `parrot` and the password stored in `PARROT_REMOTE_DESKTOP_PASSWORD` when prompted.

Railway supplies `PORT` automatically, but a GitHub-repository deploy does not create project-level variables or a public domain from `railway.json`. Generate the domain in the service's **Settings → Networking** if one is not already assigned, and configure the remote-desktop variables in **Variables**. Automatically provisioning those resources requires a Railway template or an authenticated Railway CLI/IaC apply; the repository alone cannot safely create or set Railway project secrets.

---

## 📂 Project Structure

```
├── app.py                      # FastAPI server & Chrome automation driver
├── requirements.txt            # Python library dependencies
├── all_styles.json             # Reference list of 106 art styles
├── exact_parrot_logo_text.png  # Extracted brand text logo
├── exact_parrot_logo_icon.png  # Extracted brand SVG icon
├── gens/                       # Local folder where PNG generations are saved
└── static/
    ├── index.html              # Frontend user dashboard structure
    ├── style.css               # Luxury Sage-Mint dark mode theme styles
    ├── app.js                  # Frontend events, streaming, & local storage
    └── bird.png                # Original bird silhouette favicon icon
```

---

## 📜 Credits
* **Created by**: Afroz Alam
* **Contact Email**: [inbox.afrozalam@gmail.com](mailto:inbox.afrozalam@gmail.com)
