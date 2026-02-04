# Shared Mobility Switzerland

Welcome to the **sharedmobility.ch** wiki! This repository contains the backend API and documentation for Switzerland's shared mobility platform, powered by the Swiss Federal Office of Energy (SFOE).

## About the Project

The sharedmobility.ch platform aggregates real-time data from various shared mobility providers across Switzerland, including bikes, e-bikes, scooters, mopeds, and cars. The data is standardized using the GBFS (General Bikeshare Feed Specification) format and made available through public APIs.

**Live Platform:** [sharedmobility.ch](https://sharedmobility.ch)  
**API Endpoint:** [api.sharedmobility.ch](https://api.sharedmobility.ch)  
**Map Visualization:** [map.geo.admin.ch](https://map.geo.admin.ch)

## Documentation

### Technical Documentation

- **[Sharedmobility.ch Map](Sharedmobility.ch-Map)** - Vehicle type icon mapping, GBFS to symbol conversion, and map integration details

### API Documentation

- **GeoJSON API:** `https://api.sharedmobility.ch/swisstopo?lang=de`
- **GBFS Feeds:** Provider-specific endpoints for real-time availability data

## Key Features

- **Real-time Data Aggregation:** Collects and normalizes data from 15+ mobility providers
- **GBFS Compliance:** Supports GBFS 1.0, 2.0, 2.2, and 3.0 specifications
- **Multi-Vehicle Support:** Bikes, e-bikes, cargo bikes, scooters, mopeds, cars, and more
- **Geo.admin.ch Integration:** Seamless integration with Switzerland's official geoportal

## Supported Providers

The platform aggregates data from various shared mobility providers including:

- PubliBike (bikes, e-bikes)
- Mobility (carsharing)
- Tier, Voi, Lime, Bird (e-scooters)
- Nextbike, Bond (bikes, e-bikes)
- And many more...

## Technology Stack

- **Backend:** Kotlin + Vert.x
- **Database:** MongoDB Atlas
- **Data Format:** GBFS (General Bikeshare Feed Specification)
- **Mapping:** geo.admin.ch vector tiles

## Contributing

This is a public project maintained by SFOE. For issues, feature requests, or contributions, please use the [GitHub Issues](https://github.com/SFOE/sharedmobility/issues) page.

## Related Resources

- [GBFS Specification](https://github.com/MobilityData/gbfs)
- [geo.admin.ch API Documentation](https://api3.geo.admin.ch)
- [Swiss Federal Office of Energy](https://www.bfe.admin.ch)

---

**Last Updated:** February 2026  
**Maintained by:** SFOE (Swiss Federal Office of Energy)