# Weather

A full-screen dashboard for the AcuRite 5-in-1 station **KMAEASTF114**, made for an iPad mini 4 (iOS 15).
It reads the station's data from Weather Underground. There's nothing to install.

**Live page:** https://amykukulya.github.io/weather/

## Setup on the iPad
1. Open the page in Safari → Share → **Add to Home Screen**.
2. Open it from the home-screen icon, tap ⚙︎, and paste your Weather Underground API key
   (from wunderground.com/member/api-keys). The station ID is already filled in.
3. Settings → Display & Brightness → Auto-Lock → **Never**, and keep the iPad plugged in.

The API key is saved only on the iPad (in the page's local storage), never in this repo.

## What it shows
- Temperature, feels-like, today's high and low, and a 24-hour chart
- Wind speed, direction and gusts
- Rain: today, rate, month to date, year to date (history back to January of last year loads once (up to 500 days per day of loading, to stay under Weather Underground's limit), then is cached on the iPad)
- Humidity, dew point, pressure and its 3-hour trend
- 5-day forecast
- **Charts** (tap 📈 Charts, the temperature tile, or the rain tile): Day (24 h temperature + hourly rain), Week and Month (daily high/low + daily rain), Year (average high/low + rain per month). **🌧 Rain** tab: rain totals per day (60 days), week (26 weeks), month (24 months) or year, plus this year's running total against last year. **💨 Wind** tab (or tap the wind tile): Day shows wind and gusts with direction over 24 hours; Week, Month and Year show the peak gust and average wind per day or month. Tap any bar for details; it returns to the dashboard after 3 minutes idle.

Refresh rates stay under Weather Underground's free limit of 1,500 calls a day.
