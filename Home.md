Weather data integration and analysis tools supporting thermal performance modeling and climate analysis in BIM and CAD systems.

* **Target Framework:** `netstandard2.0`

The weather data library of the DiGi ecosystem. It provides lightweight, serializable domain models for hourly meteorological data: an indexed `Weather` container and per-hour `WeatherRecord` measurements (temperature, humidity, pressure, radiation, illuminance, wind, sky cover, and more). Built on the DiGi.Core `SerializableObject` pattern, every model supports JSON persistence, cloning, and polymorphic deserialization, and targets .NET Standard 2.0.

## 📦 API Reference
* **[DiGi.Weather Assembly](DiGi.Weather/index)** — namespace index for the generated API documentation.
* **Namespaces:** [DiGi.Weather.Classes](DiGi.Weather/DiGi.Weather.Classes) (`Weather`, `Weather<TWeatherRecord>`, `WeatherRecord`) | [DiGi.Weather.Interfaces](DiGi.Weather/DiGi.Weather.Interfaces) (`IWeatherObject`, `IWeatherSerializableObject`, `IWeatherRecord`)

*The API pages are regenerated from XML documentation and synced to this wiki automatically on every push to `main`.*

### 🔗 Dependencies
*   [DiGi.Core](https://github.com/DiGi-Organization/DiGi.Core/wiki)

---

## 🌐 DiGi Ecosystem
* **Foundational:** [DiGi.Core](https://github.com/DiGi-Organization/DiGi.Core/wiki) | [DiGi.Math](https://github.com/DiGi-Organization/DiGi.Math/wiki) | [DiGi.Unit](https://github.com/DiGi-Organization/DiGi.Unit/wiki) | [DiGi.Log](https://github.com/DiGi-Organization/DiGi.Log/wiki)
* **Geometry & Graphics:** [DiGi.Geometry](https://github.com/DiGi-Organization/DiGi.Geometry/wiki) | [DiGi.GLTF](https://github.com/DiGi-Organization/DiGi.GLTF/wiki) | [DiGi.Rhino](https://github.com/DiGi-Organization/DiGi.Rhino/wiki)
* **GIS & Data:** [DiGi.GIS](https://github.com/DiGi-Organization/DiGi.GIS/wiki) | [DiGi.OSM](https://github.com/DiGi-Organization/DiGi.OSM/wiki) | [DiGi.BDOT10k](https://github.com/DiGi-Organization/DiGi.BDOT10k/wiki)
* **Simulation:** [DiGi.Analytical](https://github.com/DiGi-Organization/DiGi.Analytical/wiki) | [DiGi.Solar](https://github.com/DiGi-Organization/DiGi.Solar/wiki) | [DiGi.Tas](https://github.com/DiGi-Organization/DiGi.Tas/wiki)

*Part of the DiGi software suite for BIM and CAD integrations.*

