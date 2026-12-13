# Data Dictionary
## Main Table: race_results

The `race_results` table contains historical Formula 1 race result records.

### 1. Dataset Structure

| Dataset | Rows | Columns |
|---|---:|---:|
| Training | 5,517 | 34 |
| Validation | 919 | 34 |
| Testing | 480 | 34 |

### 2. Column Descriptions

| Column | Description |
|---|---|
| `raceId` | Unique identifier of the race |
| `year` | Season year |
| `round` | Race round within the season |
| `positionDisplayOrder` | Display order of the race result |
| `positionNumber` | Numeric finishing position |
| `positionText` | Text representation of the result |
| `driverNumber` | Driver's racing number |
| `driverId` | Driver identifier |
| `constructorId` | Constructor identifier |
| `engineManufacturerId` | Engine manufacturer identifier |
| `tyreManufacturerId` | Tyre manufacturer identifier |
| `sharedCar` | Indicates whether a car was shared |
| `laps` | Number of laps completed |
| `time` | Recorded race time |
| `timeMillis` | Race time in milliseconds |
| `timePenalty` | Time penalty |
| `timePenaltyMillis` | Time penalty in milliseconds |
| `gap` | Time gap to the preceding driver |
| `gapMillis` | Time gap in milliseconds |
| `gapLaps` | Lap difference |
| `interval` | Interval to the preceding driver |
| `intervalMillis` | Interval in milliseconds |
| `reasonRetired` | Recorded reason for retirement or result status |
| `points` | Championship points awarded |
| `polePosition` | Pole position indicator |
| `qualificationPositionNumber` | Numeric qualifying position |
| `qualificationPositionText` | Text representation of qualifying position |
| `gridPositionNumber` | Numeric starting grid position |
| `gridPositionText` | Text representation of starting grid position |
| `positionsGained` | Positions gained during the race |
| `pitStops` | Number of pit stops |
| `fastestLap` | Fastest lap indicator |
| `driverOfTheDay` | Driver of the Day indicator |
| `grandSlam` | Grand Slam indicator |

### 3. Target Variables

| Task | Target | Description |
|---|---|---|
| Classification | Derived from `positionNumber` | Classified / Not Classified |
| Regression | `positionNumber` | Finishing position for classified drivers |

**Classification rule:**
- `positionNumber` is not missing → Classified.
- `positionNumber` is missing → Not Classified.

Not Classified includes statuses such as DNF, DNS, DSQ, NC, DNQ, and DNP.

### 4. Feature and Leakage Considerations

**Potential Pre-Race Features**
- `year`
- `round`
- `qualificationPositionNumber`
- `qualificationPositionText`
- `gridPositionNumber`
- `gridPositionText`

These features must be verified as available before the prediction time.

**Identifiers – Require Review**
- `raceId`
- `driverId`
- `driverNumber`
- `constructorId`
- `engineManufacturerId`
- `tyreManufacturerId`

**Target Columns – Exclude From Inputs**
- `positionNumber`
- `positionText`

**Post-Race Information – Exclude From Pre-Race Inputs**
- `positionDisplayOrder`
- `laps`
- `time`
- `timeMillis`
- `timePenalty`
- `timePenaltyMillis`
- `gap`
- `gapMillis`
- `gapLaps`
- `interval`
- `intervalMillis`
- `reasonRetired`
- `points`
- `positionsGained`
- `pitStops`
- `fastestLap`
- `driverOfTheDay`
- `grandSlam`

**Unverified Feature**
- `polePosition` – excluded from consideration for now because its meaning was inconsistent with qualifying and grid positions in the inspected records.

### 5. Important Note

These descriptions and feature classifications are based on the initial data inspection. Final feature selection and data quality decisions will be documented during the cleaning and preprocessing stages.
