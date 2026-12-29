
# VesselSense
## Maritime Equipment Condition Monitoring & Maintenance Intelligence System

**An end-to-end industrial data solution combining PostgreSQL database development, SQL data management, vibration analytics and Power BI reporting.**

**Project context:** Eniotech Solutions  
**Industry:** Maritime Technology / Industrial Analytics  
**Database:** PostgreSQL 14+  
**Database administration:** pgAdmin  
**Business Intelligence:** Microsoft Power BI  
**Data preparation:** Microsoft Excel  
**Data classification:** Synthetic / Simulated

---

## 1. Project Overview

VesselSense is a prototype equipment condition-monitoring and maintenance intelligence solution designed around maritime equipment operations.

The project demonstrates how structured equipment readings can be captured, organised, validated, analysed and presented through an integrated data architecture.

It combines a relational PostgreSQL database, SQL-based data ingestion and validation, and a Power BI monitoring dashboard.

The objective is to improve equipment condition visibility, identify abnormal vibration patterns and support structured maintenance follow-up.

## 2. Business Problem

Industrial equipment requires consistent condition monitoring to identify potential deterioration and maintenance requirements.

When equipment readings are maintained in disconnected spreadsheets, technical teams may find it difficult to:

- Maintain consistent sensor records.
- Track historical equipment measurements.
- Identify abnormal operating patterns.
- Monitor equipment exceptions.
- Maintain a structured maintenance history.
- Generate consistent operational reports.

VesselSense explores a structured approach to addressing these challenges.

## 3. Solution Architecture

The solution comprises five connected layers:

1. **Monitoring framework:** 50 sensor points distributed across 11 equipment groups.
2. **Database management:** PostgreSQL relational database for equipment, sensors, readings, alarms and work orders.
3. **Data processing:** CSV ingestion, SQL validation, relational integrity and reporting views.
4. **Business intelligence:** Power BI dashboards for condition monitoring and operational reporting.
5. **Maintenance intelligence:** Exception tracking, work-order references, ownership and due-date management.

## 4. Monitoring Framework

The prototype covers 11 equipment groups:

- Main Engine Port (ME-P)
- Main Engine Starboard (ME-S)
- Diesel Generator 1 (DG-1)
- Diesel Generator 2 (DG-2)
- Sea Water Pump 1 (SWP-1)
- Sea Water Pump 2 (SWP-2)
- Controllable Pitch Propeller (CPP-1)
- Air Conditioning Unit 1 (AC-1)
- Air Conditioning Unit 2 (AC-2)
- Ventilation Fan 1 (VF-1)
- Ventilation Fan 2 (VF-2)

The sensor register contains exactly 50 sensor points, identified as S01–S50.

### Measurement variables

- Acceleration RMS
- Velocity RMS
- Peak acceleration
- Crest factor
- Bearing temperature
- Operating load

## 5. Database Development

The PostgreSQL database uses a dedicated `vibration` schema.

### Relational tables

| Table | Description |
|---|---|
| equipment | Equipment and asset register |
| sensors | Sensor locations and asset relationships |
| sensor_readings | Historical vibration measurements |
| alarm_events | Watch and alarm event history |
| maintenance_work_orders | Maintenance actions and work orders |
| sensor_readings_import | CSV staging and ingestion |

### Database engineering

The SQL implementation includes:

- Primary and foreign key relationships.
- Data types and validation constraints.
- Numeric measurement validation.
- Sensor identifier validation.
- Indexes for equipment, sensor and timestamp queries.
- Conflict-safe database imports.
- Structured staging and insertion workflow.

### Reporting views

**powerbi_vibration_readings**

Provides a reporting-friendly view of the 18 business fields required for Power BI.

**daily_sensor_coverage**

Provides daily reading counts, distinct sensor counts, equipment group coverage and simulated-data counts.

## 6. Data Ingestion and Validation

The initial SQL import script was generated from the November monitoring tracker.

It contains over 2000 daily vibrational synthetic readings, 50 sensor mappings and five reading dates between November  and December, 2026.

The ingestion workflow:

1. Prepare the monitoring tracker in Excel.
2. Export as CSV UTF-8.
3. Load records into the SQL staging table.
4. Validate imported records and field formats.
5. Insert valid readings into the main database.
6. Run SQL queries to verify sensor coverage and reading completeness.

Additional synthetic daily readings were subsequently developed for dashboard testing.

## 7. Power BI Dashboard

The Power BI dashboard presents equipment condition and monitoring information.

### Dashboard indicators

- Total readings.
- Total monitored devices.
- Normal readings.
- Watch readings.
- Alarm readings.

### Analytical views

- Equipment and asset monitoring matrix.
- Vibration measurement trends.
- Condition exception reporting.
- Maintenance action tracking.
- Weekly reporting filters.

The dashboard is designed to make equipment monitoring information easier to interpret and communicate.

## 8. Maintenance Intelligence

The database includes dedicated structures for alarm events and maintenance work orders.

These support:

- Watch and Alarm classifications.
- Event acknowledgement and closure.
- Work-order identification.
- Action ownership.
- Maintenance due dates.
- Historical maintenance follow-up.

A simulated recurring exception involving sensor S50 on Ventilation Fan 2 demonstrates the intended monitoring and escalation workflow.

## 9. Technology Stack

| Technology | Application |
|---|---|
| PostgreSQL | Relational database |
| SQL | Database design, ingestion and validation |
| pgAdmin | Database administration |
| Microsoft Excel | Dataset preparation |
| Power BI | Data visualisation and reporting |

## 10. Project Delivery and Skills Demonstrated

- Industrial data solution planning.
- Relational database design.
- SQL development and data management.
- Data quality and validation.
- Operational KPI development.
- Business intelligence dashboard development.
- Maintenance workflow design.
- Technical project coordination.
- Industrial digitalisation.

## 11. Implementation Status

**Completed**
- Monitoring framework design.
- 50-point sensor register.
- PostgreSQL schema and relational table definitions.
- SQL import workflow and initial tracker import script.
- SQL reporting views.
- Synthetic monitoring dataset development.
- Power BI dashboard development.

**Pending**
- Final reconciliation and packaging of the extended historical dataset.
- Live sensor and vessel-system integration.
- Production deployment.
- Automated real-time alerts.
- Validated predictive modelling.

## 12. Data Disclaimer

All readings used in this portfolio demonstration are synthetic and intended for testing, training and demonstration.

The project does not represent live vessel telemetry, actual equipment measurements or verified operational outcomes.

Live integration and production deployment have not yet been completed.

---

**Developed by Favour Tumbra Egberike**  
Industrial Data Analytics | Technology Project Management | Business Intelligence
