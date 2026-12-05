# Robb Lankston, b<sup>2</sup>

Principal Cloud, Data & Geospatial Systems Architect based in Seattle, WA (**Desert Research Institute / PNW AirFire** & **Lankston Consulting, LLC**). I architect multi-account cloud infrastructure, serverless meteorological/geospatial lakehouses, applied ML platforms, and high-performance scientific modeling systems at national and continental scale.

[![Website](https://img.shields.io/badge/Website-lankstonconsulting.com-blue?style=flat-square&logo=google-chrome&logoColor=white)](https://www.lankstonconsulting.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Robb_Lankston-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/robblankston/)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--8227--2776-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0000-0002-8227-2776)
[![Email](https://img.shields.io/badge/Email-Contact_Me-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:robb@lankstonconsulting.com)

### 🛠️ Core Expertise & Tech Stack
<table border="0">
  <tr>
    <td valign="top" width="50%">
      <strong>☁️ Cloud, Security & Platform Architecture</strong><br/>
      • Multi-Account AWS (<code>ECS Fargate</code>, <code>CloudFront</code>, <code>WAFv2</code>, <code>VPC</code>, <code>KMS</code>, <code>SageMaker</code>) &amp; GCP<br/>
      • <code>Terraform</code> (HCL), <code>OIDC</code> Federation (Authentik), FinOps &amp; Secret Rotation<br/>
      • <code>OpenTelemetry</code>, Prometheus/Grafana, Reusable CI/CD &amp; AWS CodeBuild
    </td>
    <td valign="top" width="50%">
      <strong>🌍 Geospatial, Data Lakehouse &amp; ML</strong><br/>
      • Cloud-Native Spatial &amp; Met Data (<code>Kerchunk</code>, <code>Zarr v3</code>, <code>GeoParquet</code>, <code>COG</code>, <code>PMTiles</code>, <code>PostGIS</code>)<br/>
      • <code>Python</code>, <code>TypeScript</code>, <code>Rust</code> (CXX/SoA), <code>C++</code>, <code>SQL</code>, <code>R</code><br/>
      • Distributed ML &amp; Earth Observation (<code>Dask</code>, <code>Xarray</code>, <code>Rasterio</code>, <code>LightGBM</code>, GEE)
    </td>
  </tr>
</table>

### 🚀 Flagship Platforms & Projects

#### 🛡️ Production Cloud Modernization, Prefect ECS Cutover & Stack Security *(PNW AirFire)*
Led the zero-downtime migration of **41+ scheduled Prefect ETL pipelines** and vector tile/API clusters (**Martin / Varnish / PostGIS**, FastAPI) from legacy EC2 infrastructure onto hardened **AWS ECS Fargate**—retiring idle legacy compute, eliminating cross-VPC DB hairpinning, enforcing CloudFront/WAFv2 origin lockdowns with automated KMS secret rotation, unifying multi-agency **OIDC SSO**, and validating cutover parity with **OpenTelemetry**, **Grafana**, and automated **CI/CD** runners.

#### 🔥 PB-Piedmont & BlueSky Modeling Modernization *(DRI / PNW AirFire)*
Re-architecting DRI's nocturnal smoke and superfog workbench alongside **BlueSky Playground v4** on a shared cloud-native FastAPI/ECS Fargate platform—featuring a 3-AZ `fck-nat` VPC, trinational (`US/CA/MX`) GeoParquet receptor workflows, offline/ICP Protomaps vector basemaps, OIDC authentication, and parallel multi-arch CI/CD.

#### 🌩️ Serverless Meteorological Lakehouse & ML Workbench *(PNW AirFire)*
100% serverless AWS meteorological lakehouse (`Kerchunk` + `Zarr v3` + AWS Glue) indexing multi-year NOAA HRRR and operational RRFS archives for ML training, paired with a FinOps-guarded **Amazon SageMaker Studio** platform and **CMAP** multi-dimensional environmental observation overlays.

#### 🌾 [Fuelcast](https://fuelcast.net/) & Rangeland Productivity Monitoring Service (RPMS)
Continental 30m Western US rangeland forage and fuel ML forecasting (`Google Earth Engine`, `Dask`, `Xarray`, `LightGBM`) paired with an operational 30m CONUS Landsat productivity dataset delivered via Cloud-Optimized GeoTIFFs.

#### 🌲 [RVS (Rangeland Vegetation Simulator)](https://github.com/rlank/RVS)
High-performance `C++` simulator modeling non-forested vegetation succession, biomass, fuel characteristics, and disturbance integrated with the U.S. Forest Service's **Forest Vegetation Simulator (FVS)**—modernized with a pure **Rust** math kernel and Structure-of-Arrays (SoA) batch engine.

#### 🪵 HWPC Calculator & Forsys
Massively parallel AWS `Dask` distributed backend for the USFS Harvested Wood Products Carbon Calculator (USFS CIO) and containerized GCP microservices operationalizing the Oregon State University / USFS Forsys landscape treatment system.

### GitHub Analytics
<p align="left">
  <img src="profile/stats.svg" height="150" alt="GitHub Stats" />
  <img src="profile/top-langs.svg" height="150" alt="Top Languages" />
</p>

### 🎵 Fun Fact
When I’m not building cloud data pipelines or ecological simulators, you can find me playing traditional Irish music in the Seattle session scene. 🎻

***
*Feel free to reach out for collaborations on geospatial software, ecological modeling, or cloud data architecture!*
