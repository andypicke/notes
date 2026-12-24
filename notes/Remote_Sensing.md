# Remote Sensing


**Summary**: Notes on satellite and aerial imagery, Earth observation data, and the models and tools built on them.
**Last updated**: 2026-12-24

---

- [Satellite Land Surface Temperature Is Not Air Temperature](https://www.linkedin.com/feed/update/urn:li:activity:7478690057026207745/): LinkedIn post by TC Chakraborty arguing that satellite-derived land surface temperature (LST) should not be used to quantify heat hazard ([[Natural_Hazards]]). Daytime LST is usually much hotter than the air people feel, and it overstates the air-cooling benefits of city trees ([[Urban_Planning]]). **Keywords**: land surface temperature, air temperature, urban heat island, extreme heat, heatwaves, urban trees
    - Sources cited in the post:
        - [Crowdsourced air temperatures contrast satellite measures of the urban heat island and its mechanisms](https://doi.org/10.1126/sciadv.abb9569) (2021)
        - [Lower Urban Humidity Moderates Outdoor Heat Stress](https://doi.org/10.1029/2022AV000729) (2022)
        - [Residential segregation and outdoor urban moist heat stress disparities in the United States](https://doi.org/10.1016/j.oneear.2023.05.016) (2023)
        - [Daytime cooling efficiencies of urban trees derived from land surface temperature are much higher than those for air temperature](https://doi.org/10.1088/1748-9326/ad30a3) (2024)
        - [Satellite-derived Land Surface Temperatures Strongly Mischaracterise Urban Heat Hazard](https://doi.org/10.48550/arXiv.2509.16568) (2025)
- [The Technical Debt of Earth Embedding Products](https://cloudnativegeo.org/blog/2026/02/the-technical-debt-of-earth-embedding-products/): Article comparing different Earth [[Embeddings]] products (e.g. AlphaEarth, Clay, Tessera, Major TOM) on format, resolution, storage and cost. Argues that inconsistent distribution, not model quality, is the bottleneck, and recommends cloud-native formats such as GeoParquet, COG and Zarr. **Keywords**: earth embeddings, geospatial foundation models, GeoParquet, TorchGeo, cloud-native, storage costs

## Related Notes

- geospatial-skills, a catalog of geospatial skills for AI coding agents: see [[AI]]
- agribound, field boundary delineation from satellite imagery: see [[Agriculture]]
