# No_Compass_Qibla
no compass QIBLA FINDER | محدد القبلة
===========================

CONTENTS
- index.html: the complete first prototype. No build tools or backend required.

RUN LOCALLY
1. Upload index.html to a static web host with HTTPS (GitHub Pages, Cloudflare Pages, Netlify, etc.).
2. Open the HTTPS URL on your phone.
3. Allow location access, preferably outdoors with GPS enabled.
4. Press “Find my Qibla” / “حدد اتجاه القبلة”.

IMPORTANT TECHNICAL NOTES
- The prototype uses OpenStreetMap tiles and Leaflet 1.9.4 from public CDNs. Internet access is required.
- Browser geolocation generally requires HTTPS (or localhost during local development).
- The Qibla bearing is calculated as the initial great-circle bearing from the user's GPS coordinates to the Kaaba.
- The map is kept north-up. A 150 m initial segment and arrow show the local direction toward the Kaaba.
- No magnetometer or device orientation sensor is used.
- Without a magnetic compass or another physical reference, a map alone cannot establish which way the person is physically facing. Users need recognizable nearby roads/buildings/landmarks to match the map to their surroundings.
- Zooming improves visual readability only; it does not improve GPS accuracy.
- Public OpenStreetMap tile servers have a usage policy and are not an unlimited production tile service. For substantial public traffic, use a suitable tile provider or self-hosted tiles, while retaining attribution.
- This is a prototype, not a certified religious or surveying instrument. GPS error, map data, and Earth's ellipsoidal shape may introduce small differences. The formula uses a spherical Earth approximation suitable for ordinary Qibla direction display.

PRIVACY
The app does not send location to an application backend. The browser requests GPS permission. Map tile requests to OpenStreetMap expose the tile coordinates needed to display the map, as with ordinary map browsing.
