Solargis JSON schemas define JSON instances of:
* datasets (e.g., API responses)
* requests: may not be fully aligned with current Solargis products. Please, always refer to the official [Solargis documentation](https://kb.solargis.com/) as the primary source. 
 
**Note**: This repository may contain content that is not reflected in current Solargis products.

### RELEASE NOTES:
- **v1.1.14** (Dec 2, 2026): Historical forecast: processingTime is accepted and ignored when leadPeriods contain only H* / M* lead periods (previously rejected), as it already was by the H* / M* lead periods of a mixed request; it is used by the D* lead periods only and stays required when one is present. Example ts_historical_forecast_request_invalid_due_to_schema.json renamed to ts_historical_forecast_request_concatenated_H1_processing_time_ignored.json, now valid.
- **v1.1.13** (Nov 24, 2026): forecastBlendingScheme takes a scheme name; an inline scheme definition is for internal use only. Amended Nov 25, 2026: sub-hourly lead periods M30_0-M30_5 removed (M15_0-M15_11 stay). historicalForecast.sources moved to the request property forecastSources, shared by the TS request (live forecast) and the TS historical forecast request; the processing module solargis/historicalForecast lists it as forecastSources. Its default is [NWP_FORECAST, NOWCAST] for every lead period, D1-D4 included, where the per-model NOWCAST columns come empty. NOWCAST alone is accepted for the live forecast, D0, H*, M* and SINGLE (rejected only with D1-D4), with NaN where the nowcast does not reach.
- **v1.1.12** (Nov 19, 2026): Long-term average request: timeAlignment accepts START only (default START), as long-term averages are labelled with the start of their month or year. LTA example requests carry outputFormat, so they are valid public LTA requests.
- **v1.1.11** (Nov 04, 2026): Historical forecast lead periods use Solargis delivery names D0-D4 and H0-H4 instead of ISO 8601 durations (P0D-P4D, PT0H-PT4H), in historicalForecast.leadPeriods, the column suffixes (e.g. GHI_D1, PVOUT_H1) and the dataset column metadata leadPeriod. forecastBlendingScheme also accepts an inline scheme definition, next to a scheme name. historicalForecast.sources defaults to [NWP_FORECAST, NOWCAST] also for D0 (previously [NWP_FORECAST]); NOWCAST next to NWP_FORECAST is accepted with every lead period; it does not reach D1-D4, where its per-model columns are returned empty, so the set of columns does not depend on the lead. The historical forecast request accepts timeStep PT1M, PT5M and PT10M too (inline enum, the values of the legacy route), no longer the TS request enum. New sub-hourly lead periods M15_0-M15_11 and M30_0-M30_5: delivery every 15 or 30 minutes, each time step from the latest delivery made at least that many intervals before it (M15_2: 30 minutes); they can be combined with H*. leadPeriods may also mix D* with H* / M*: processingTime is required when leadPeriods contain a D* lead period and forbidden otherwise, and applies to the D* lead periods only. historicalForecast.processingDateTime pattern requires seconds, as its date-time format already did. New example ts_dataset_historical_forecast.json: a historical forecast dataset with the processing modules solargis/forecastBlending (scheme, models) and solargis/historicalForecast (the applied historicalForecast: type, leadPeriods, processingTime or processingDateTime as sent, resolved sources), both with their fields in details. New forecastModels in the TS and TS historical forecast requests: the forecast models' own values instead of a blended forecast, ALL or a list of models, exclusive with forecastBlendingScheme and includeForecastModelColumns; the models delivered are listed in the processing module solargis/forecastModels.
- **v1.1.10** (Oct 16, 2026): Added the public TS historical forecast request (solargis_public_TS_historical_forecast_request.schema.json) with the historicalForecast definition in solargis_historical_forecast.schema.json. Added forecastBlendingScheme as TS request property. The TS request no longer accepts historicalForecast. Added includeForecastModelColumns as TS request property (per-model forecast columns next to the blended forecast). Added leadPeriod and forecastModel to dataset column metadata. Unified PV configuration schema updated to 0.3.0 (Oct 19, 2026): inverter selfConsumption (with standbyConsumption, replacing the Sandia Pnt parameter), system-level losses.systemAuxiliaryLosses replacing losses.selfConsumption, optional module nameplatePowerTolerance, startPower for constant-efficiency inverters, inverter parameters no longer required.
- **v1.1.9** (Oct 9, 2026): Added 'PT30M' as supported timeStep for TS API public request.
- **v1.1.8** (Oct 9, 2026): Corrected the utcOffset description: when it is missing, the offset is derived from the site longitude (nearest whole hour), not UTC.
- **v1.1.7** (Aug 26, 2026): Added the unified pvConfiguration schema supporting more simulation engines; removed pvConfiguration v1, gtiConfiguration v1. Added new properties for dataset (projectCode), column (qualityControl, instrumentCoordinates); License (licenseCode, attribution, citation, dataSharing), Instrument (ventilationHeating, shadingTechnology), Environment (landscapeRepresentativeness, surroundings, photoDocumentation), Report (satelliteRegion, comparisonModelType, reportPublishing, validationSitePublishing). Added categoryScheme into column metadata. Added optional Site properties (nameShort, confidential).
- **v1.1.6** (Jan 07, 2026): Added 'outputRoundingLevel' as request property.
- **v1.1.4** (Jun 24, 2025): Added 'PT1M' as supported timeStep for TMY public request. Preparation for having PV system in requests (not yet implemented).
- **v1.1.3** (Apr 3, 2025): Changed time step pattern to cover almost complete ISO 8601 durations standard. Added 'unitless' as supported unit.
- **v1.1.2** (Mar 5, 2025): Added validationPriority to DataColumnMetadata plus its enum
- **v1.1.1** (Dec 16, 2024): Added public TS API request, PvEnergySystemMetadata type added into dataset metadata. TimeShift deprecated as a part of history object in dataset metadata, new timeShifts object added. DataColumnMetadata extended with dataQuality, maintenanceQuality, columnNotes, report added to DatasetMetadata.
- **v1.1.0** (Jun 18, 2024): GtiMountingTrackerOneAxisVertical mounting type has backtracking required, TestGroups object redefined 
- **v1.0.10** (May 29, 2024): Adding new units - W/kWp.
- **v1.0.9** (May 6, 2024): Adding two data parameters - LOSS_SNOW and LOSS_SOIL.
- **v1.0.8** (Mar 21, 2024): Adding new unit mm/hour for the precipitation rate parameter.
- **v1.0.7** (Feb 29, 2024): Allowing null value in dataset.DataColumnMetadata.properties.flagColumnName.
- **v1.0.6** (Jan 17, 2024): Added two new units for energy system's related parameters (into common enums).
- **v1.0.5** (Sep 25, 2023): Added new types (test group), properties (dataset.dataOrigin), column types and units (air pollution, PV domain, Solargis Analyst), column catalogue
- **v1.0.4** (Apr 24, 2023): Added AUTODETECT-P1D as a new enum value for the fromDate request property, added SOLARGIS_JSON_HIGH_PREC_FLOAT output format for special use cases.
- **v1.0.3** (Mar 13, 2023): Added Environment common type (wraps horizon and surface albedo), added internal request property 'requestId'.
- **v1.0.2** (Mar 8, 2023): Updated GTI sub-schema and examples, repo refactored (folder v1 deleted).
- **v1.0.1** (Mar 7, 2023): Column names refactored, new UncertaintyColumnTypesEnum added, groundAlbedo renamed to surfaceAlbedo. RequestType is not required for public requests.
- **v1.0.0** (Feb 16, 2023): Redefined request property utcOffset from int to string e.g, '9' changed to '+09:00'.


### Versioning guidelines
We use git branches for each new schema version. The main branch is always synced with the latest version branch.
For versioning our JSON schemas, we use semantic versioning (SemVer). Semantic versioning uses a three-part version number: MAJOR.MINOR.PATCH. Here's how you should update the version number for different types of changes.

#### MAJOR version
Incremented for breaking changes. This is when changes are made that are not backward-compatible. Examples include:

* Removing required fields.
* Changing data types of existing fields.
* Renaming fields.
* Altering the structure in a way that existing documents will no longer validate.
#### MINOR version
Incremented for adding functionality in a backward-compatible manner. This includes:

* Adding new optional fields.
* Introducing new features that do not affect existing functionality.
* Adding new definitions or sub-schemas that don't break existing validations.
#### PATCH version
Incremented for backward-compatible bug fixes. This might include:

* Fixing typos.
* Clarifying documentation within the schema.
* Minor changes that do not affect the validation of existing documents.
