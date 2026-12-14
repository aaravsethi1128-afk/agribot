AGRIBOT SMART AGRICULTURE ROVER — PWA STARTER

Files:
- index.html: dashboard and mock simulator
- manifest.webmanifest: installable web-app metadata
- sw.js: basic offline app-shell cache
- icon.svg: app icon

Run locally:
1. Extract this ZIP.
2. Open a terminal in the extracted folder.
3. Run: python -m http.server 8000
4. Open http://localhost:8000 in a browser.

For Android installation:
- Host the files on an HTTPS static host (GitHub Pages is one option).
- Open the hosted URL in Chrome on Android.
- Use Chrome menu > Install app / Add to Home screen.

Important:
- This is currently a mock simulator. The ESP32 Wi-Fi endpoint is not implemented.
- The camera preview and disease checker are placeholders.
- The automatic mode is a soil-moisture demo routine only; it does not autonomously navigate.
- Do not connect real motors/pump/servo until matching firmware, motor drivers, power supplies,
  hardware emergency-stop behavior and safe wiring have been checked by a teacher/adult.
- A browser PWA hosted over HTTPS may not be able to reach an ESP32 HTTP endpoint in all browser
  configurations because of mixed-content/CORS restrictions. For the final integration, we should
  choose and test a same-network connection method before claiming compatibility.
