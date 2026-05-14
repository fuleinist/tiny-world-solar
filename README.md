# tiny-world-solar

> Rooftop solar potential mapped as an explorable 3D world.

## Concept

Every cell is a rooftop or parcel. Brightness and object placement reflect solar irradiance â€” high-yield rooftops glow with sun-crop tiles, shaded areas stay under tree canopy. Panel installations appear as upgraded house tiles with solar symbols. Seasonal animation shows how sun angle changes yield across the year.

## Data Sources

- **Primary:** [Google Sunroof API](https://sunroof.withgoogle.com/) â€” available via their data portal
- **Fallback / EU:** [Solargis](https://solargis.com/) â€” free tier for demo data
- **Global irradiance:** [PVGIS](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system_en) â€” open dataset
- **Building footprints:** [OpenStreetMap](https://www.openstreetmap.org/) building polygons

## Terrain Mapping

| Solar Metric | Tile / Object |
|---|---|
| Annual yield > 1400 kWh/kWp | Full sun crop (corn/sunflower, bright) |
| Annual yield 1000â€“1400 kWh/kWp | Moderate crop (wheat, medium) |
| Annual yield 600â€“1000 kWh/kWp | Sparse grass |
| Heavy shade (tree overbuilding) | Tree tile above building cell |
| Panel installed | House + solar overlay |
| No roof / not buildable | Water or stone |
| Rooftop type: flat | Stone / path tiles |
| Rooftop type: pitched | House cluster |

## Core Components

```
tiny-world-solar/
â”œâ”€â”€ index.html
â”œâ”€â”€ src/
â”‚   â”œâ”€â”€ irradiance.js       # PVGIS / Sunroof data fetch + yield calc
â”‚   â”œâ”€â”€ building-mesh.js    # OSM building polygons â†’ world cells
â”‚   â”œâ”€â”€ panel-sim.js        # Panel installation + seasonal yield calc
â”‚   â””â”€â”€ world-sync.js       # tiny-world-builder adapter
â”œâ”€â”€ data/
â”‚   â”œâ”€â”€ cities.json         # Supported cities with bbox + PVGIS params
â”‚   â””â”€â”€ sample-region.json  # Demo data (London 1kmÂ²)
â”œâ”€â”€ README.md
â””â”€â”€ package.json
```

## Getting Started

```bash
npm install
```

Get a PVGIS API key (free): https://re.jrc.ec.europa.eu/api/register

```bash
# Download irradiance for a bounding box (lat, lng, lat, lng, km resolution)
node src/irradiance.js \
  --bbox 51.4,-0.2,51.6,0.1 \
  --output data/london-sample.json \
  --res 0.5

npm run dev
```

Open `http://localhost:3000`, select the "london" region from the command palette.

## Panel Simulation

Model different panel configurations on any cell:

```js
const result = simulatePanels({
  cell,           // { x, z, yield_kwh, orientation }
  angle: 35,      // panel tilt degrees
  azimuth: 180,   // compass heading
  efficiency: 0.22, // panel efficiency
  area_m2: 30
});
// result = { kwh_per_year, monthly_kwh[], equivalent_co2_kg }
```

Install panels on a cell via agent tool:

```json
{
  "name": "install_solar_panels",
  "parameters": {
    "properties": {
      "x": { "type": "integer", "description": "Grid X" },
      "z": { "type": "integer", "description": "Grid Z" },
      "kwp": { "type": "number", "description": "System size in kWp" },
      "angle": { "type": "integer", "default": 35 }
    },
    "required": ["x", "z", "kwp"]
  }
}
```

## Seasonal Animation

Run the animation mode to see how sun angle changes yield per season:

```bash
node src/irradiance.js --season-animation --region london
```

The world rebuilds cells with seasonal irradiance values. Pan forward to summer, back to winter.

## Agent Tools

Install [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit):

```bash
npm install @fuleinist/tiny-world-builder-agentkit
```

Tools:
- `get_cell_yield(x, z)` â†’ annual kWh, monthly breakdown, CO2 offset
- `install_panels(x, z, kwp)` â†’ place panel tile, update cell stats
- `compare_cells(x1, z1, x2, z2)` â†’ ROI comparison between two rooftops
- `get_optimal_angle(lat, lng)` â†’ recommended tilt for this latitude

## TODO

- [ ] OSM building polygon â†’ grid cell auto-mesh generator
- [ ] Shadow simulation (trees, nearby buildings casting shade per time of day)
- [ ] Financial layer: cost, feed-in tariff, payback period per cell
- [ ] Battery storage simulation per household
- [ ] City-wide aggregate stats panel

## License

MIT