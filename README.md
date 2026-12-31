<p align="center"><img src="assets/banner.svg" width="100%" alt="Camping: 3,326 API endpoints for AI agents. agentpopulation.com."></p>

# Camping API endpoints

**3,326 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 903 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Camping_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 3,326.

Selection rule: rows whose title contains one of these words: `camp, campground, campgrounds, camping`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Camping_API_Endpoints_AgentPopulation_part01.csv.gz` | 3,326 |
| `data/Camping_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Camping_API_Services_AgentPopulation.csv` | 903 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization P4xL2mHKYJn1aLHf | services5.arcgis.com | 221 |
| Geospatial Analysis Lab (GsAL) at USF (ArcGIS Online) | services5.arcgis.com | 116 |
| GIS Online at UCLA (ArcGIS Online) | services7.arcgis.com | 108 |
| ArcGIS organization PN9z0HwZjGTtZhLT | services8.arcgis.com | 74 |
| wcc.sc.egov.usda.gov | wcc.sc.egov.usda.gov | 48 |
| Cal State LA (ArcGIS Online) | services1.arcgis.com | 47 |
| gis.horrocks.com | gis.horrocks.com | 41 |
| ArcGIS organization TUZOXGJ0VXTtmQu3 | services3.arcgis.com | 39 |
| service.scedc.caltech.edu | service.scedc.caltech.edu | 38 |
| ArcGIS organization 0i8WvfNdfTbWrPkh | services3.arcgis.com | 35 |

## Examples

- [Summer of 2014, Weekly Camp, Pool and Water Park Attendance](https://data.providenceri.gov/resource/8f3q-8rk8.json?$limit=5) · data.providenceri.gov · 2026-12-16
- [Camp Facilities Points facility type2](https://services.arcgis.com/q3Zg9ERurv23iysr/arcgis/rest/services/Camp_Facilities_Points_facility_type2/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Advanced GIS Lab (ArcGIS Online) · 2026-12-17
- [Theme Camp - Manchaca](https://services5.arcgis.com/P4xL2mHKYJn1aLHf/arcgis/rest/services/rich_triangle2__97791286dde34a0c/FeatureServer/11/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization P4xL2mHKYJn1aLHf · 2026-12-19
- [USFS Campgrounds](https://services2.arcgis.com/8uN5i97bMkq2Mzrt/arcgis/rest/services/Zion_Web_Map_WFL1/FeatureServer/97/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Alta Planning + Design (ArcGIS Online) · 2026-12-19
- [PWM/CityofEugene\_LaneCountyCamping / 2020 Camping](https://gis.eugene-or.gov/arcgis/rest/services/PWM/CityofEugene_LaneCountyCamping/MapServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.eugene-or.gov · 2026-12-24

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 3,143, csv 92, geojson 54, xml 37.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
