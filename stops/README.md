# Holdeplasser for Fremme (utenfor Norge)

Holdeplasser hentet fra OpenStreetMap og delt i kartruter på 0,1°, til bruk i appen Fremme / GeoWake.

- `v1/index.json`: hvilke områder som er dekket (`bbox` = minLat, minLon, maxLat, maxLon).
- `v1/tiles/<i>_<j>.json`: holdeplassene i ruta fra breddegrad `i*0.1` og lengdegrad `j*0.1`. Hver holdeplass er `[osm-id, lat, lon, navn, plattformkode (local_ref), type]`. En manglende fil innenfor et dekket område betyr at ruta ikke har holdeplasser.

Laget med `tools/lag-holdeplassfiler.py` i Fremme-repoet, fra utdrag hos download.geofabrik.de.

## Lisens
Data © OpenStreetMap-bidragsytere, https://www.openstreetmap.org/copyright

Disse filene er en avledet database og er tilgjengelige under Open Database License (ODbL) 1.0: https://opendatacommons.org/licenses/odbl/1-0/
