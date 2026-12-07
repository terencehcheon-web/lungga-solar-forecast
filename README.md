# Lungga Solar Forecast
Solomon Power planning prototype for 2 MW + 1 MW PV plants. Static application, no database or build dependencies.

## GitHub + Cloudflare Pages
1. Create a new private GitHub repository (e.g. lungga-solar-forecast).
2. Upload the contents of this folder, preserving public/index.html and public/app.js, or run:
   git init -b main
   git add .
   git commit -m "Initial Lungga solar forecast"
   git remote add origin YOUR_REPOSITORY_URL
   git push -u origin main
3. In Cloudflare dashboard > Workers & Pages, create a Pages project and connect the GitHub repository.
4. Production branch: main. Framework preset: None. Build command: exit 0. Output directory: public.
5. Deploy. Cloudflare provides the project URL. Subsequent pushes trigger redeployment.
6. For staff-only access, configure Cloudflare Access before sharing. A private GitHub repository does not make the Pages site private.

Alternative direct deploy: npx wrangler pages deploy public (requires authenticated Cloudflare account).
Local preview: python3 -m http.server 8080 --directory public

## Configuration and data
Click Fetch weather forecast for a seven-day hourly Open-Meteo forecast (requires internet and licence appropriate to commercial use). Demo mode is explicitly labelled and uses synthetic data. Coordinates are approximate and must be verified. The forecast uses GHI, not measured or plane-of-array irradiance. AC limits are fixed to plant ratings. DC ratings, availability, losses and temperature assumptions are editable, not verified. No historical training or SCADA integration.
Power = min(AC limit, DC capacity × GHI/1000 × temperature factor × loss factor) × availability.
Daily energy = sum of hourly average MW × 1 hour, grouped by local timestamp date (hour ending).
CSV exports all seven days with source and retrieval timestamp. Missing weather is shown as unavailable, not zero.
Hourly ramps do not characterize sub-hourly cloud events or provide safe dispatch limits. Validate against metered output before operational use.
Official documentation: https://developers.cloudflare.com/pages/configuration/git-integration/
Weather provider and licensing: https://open-meteo.com/
