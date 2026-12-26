<p align="center"><img src="assets/banner.svg" width="100%" alt="Israel: 11,575 API endpoints for AI agents. agentpopulation.com."></p>

# Israel API endpoints

**11,575 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 88 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Israel_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 11,575.

Selection rule: rows where `country` is `IL` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Israel_API_Endpoints_AgentPopulation_part01.csv.gz` | 11,575 |
| `data/Israel_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Israel_API_Services_AgentPopulation.csv` | 88 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Technion - Israel Institute of Technology (ArcGIS Online) | services1.arcgis.com | 3,494 |
| The GIS center - HUJI (ArcGIS Online) | services1.arcgis.com | 1,565 |
| University of Haifa (ArcGIS Online) | services5.arcgis.com | 983 |
| מכון דש"א (ArcGIS Online) | services7.arcgis.com | 952 |
| החברה להגנת הטבע (ArcGIS Online) | services1.arcgis.com | 483 |
| עיריית פתח תקווה (ArcGIS Online) | services9.arcgis.com | 433 |
| חולון (ArcGIS Online) | services2.arcgis.com | 291 |
| Bar-Ilan University (ArcGIS Online) | services6.arcgis.com | 232 |
| Jerusalem Transportation Master Plan Team (JTMT) (ArcGIS Online) | services.arcgis.com | 225 |
| מינהל התכנון (ArcGIS Online) | services2.arcgis.com | 210 |

## Examples

- [water pt Buffer cut one polygon](https://services1.arcgis.com/yAQXemoDSgzdfV2A/arcgis/rest/services/%D7%9E%D7%A4%D7%AA_%D7%90%D7%96%D7%95%D7%A8%D7%99%D7%9D_%D7%91%D7%A0%D7%98%D7%95%D7%A8online/FeatureServer/58/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Technion - Israel Institute of Technology (ArcGIS Online) · 2026-12-17
- [Countries Admin 1](https://services1.arcgis.com/yAQXemoDSgzdfV2A/arcgis/rest/services/Countries_Admin_1/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Technion - Israel Institute of Technology (ArcGIS Online) · 2026-12-17
- [linear hazards](https://services1.arcgis.com/mPH9o04hKi8EZj1o/arcgis/rest/services/environmental_struggles_WFL1/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · The GIS center - HUJI (ArcGIS Online) · 2026-12-18
- [שש דקות הליכה מהתחנה בהתחשב בטופוגרפיה - מהירות 5 קמ"ש עד 9% שיפוע](https://services.arcgis.com/IYUfZFmrlf94i3k0/arcgis/rest/services/Walkability_Web_Map/FeatureServer/6/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Jerusalem Transportation Master Plan Team (JTMT) (ArcGIS Online) · 2026-12-19
- [קווי רכבת קלה](https://services2.arcgis.com/cjDo9oPmimdHxumn/arcgis/rest/services/%D7%97%D7%95%D7%9C%D7%95%D7%9F_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · חולון (ArcGIS Online) · 2026-12-19

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 11,518, csv 54, xml 2, geojson 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
