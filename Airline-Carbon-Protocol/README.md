# Aviation Carbon Emissions and Credit Trading Platform

## Overview

A blockchain-based smart contract system for tracking airline carbon emissions, facilitating carbon credit trading between airlines, ensuring regulatory compliance, and monitoring environmental goals. Built on the Stacks blockchain using Clarity.

## Features

### Core Functionality

- **Airline Registration**: Register and manage airline companies with unique identifiers
- **Emission Tracking**: Record and verify carbon emissions for individual flights
- **Carbon Credit Trading**: Marketplace for buying and selling carbon credits between airlines
- **Compliance Monitoring**: Track regulatory compliance and assess penalties
- **Sustainability Goals**: Set and monitor emission reduction targets
- **Carbon Offset Projects**: Submit and approve carbon offset initiatives

## Data Structures

### Airline Registry
Each registered airline includes:
- Company legal name (up to 50 characters)
- IATA code (3-character international airline code)
- Primary administrator principal
- Flight count and cumulative emissions
- Environmental performance rating (0-100)
- Active status

### Flight Emission Records
Each flight record contains:
- Airline identifier
- Flight number
- Origin and destination airport codes
- Distance traveled (kilometers)
- Fuel consumed (liters)
- Passenger count
- Calculated CO2 emissions (kg)
- Block height timestamp
- Verification status

### Carbon Credit Marketplace
Listings include:
- Seller information
- Available credits
- Price per credit (micro-STX)
- Expiration block height
- Verification proof hash
- Active status

### Compliance Periods
Regulatory periods define:
- Start and end block heights
- Maximum emissions per flight
- Penalty rates for excess emissions

## Public Functions

### Airline Management

#### register-new-airline
```clarity
(register-new-airline (company-name (string-ascii 50)) (iata-code (string-ascii 3)))
```
Registers a new airline company in the platform.

**Parameters:**
- company-name: Legal name of the airline
- iata-code: 3-character IATA code

**Returns:** New airline identifier (uint)

#### authorize-employee-access
```clarity
(authorize-employee-access (airline-id uint) (employee-principal principal))
```
Grants operational permissions to an employee for airline operations.

#### revoke-employee-access
```clarity
(revoke-employee-access (airline-id uint) (employee-principal principal))
```
Removes employee operational permissions.

#### deactivate-airline-company
```clarity
(deactivate-airline-company (airline-id uint))
```
Marks an airline as inactive in the system.

### Emission Recording

#### submit-flight-emission-record
```clarity
(submit-flight-emission-record 
    (airline-id uint) 
    (flight-number (string-ascii 10))
    (origin-airport (string-ascii 4))
    (destination-airport (string-ascii 4))
    (distance-km uint)
    (fuel-consumed uint)
    (passenger-count uint))
```
Records carbon emissions for a completed flight. Automatically calculates CO2 emissions using the formula: fuel-consumed × 2.64 kg CO2/liter.

**Access:** Authorized airline employees only

#### verify-flight-emission-record
```clarity
(verify-flight-emission-record (flight-id uint))
```
Administratively verifies a flight emission record.

**Access:** Contract administrator only

### Sustainability Management

#### establish-emission-reduction-targets
```clarity
(establish-emission-reduction-targets 
    (airline-id uint) 
    (reduction-percentage uint) 
    (target-year uint)
    (baseline-year uint)
    (baseline-emissions uint))
```
Sets emission reduction commitments for an airline.

**Validations:**
- Reduction percentage must be 0-100
- Target year must be after baseline year

#### submit-carbon-offset-project
```clarity
(submit-carbon-offset-project 
    (airline-id uint) 
    (project-year uint) 
    (offset-amount uint) 
    (documentation-hash (buff 32)))
```
Submits a carbon offset project for administrative approval.

#### approve-carbon-offset-project
```clarity
(approve-carbon-offset-project (airline-id uint) (project-year uint))
```
Approves a submitted carbon offset project.

**Access:** Contract administrator only

### Carbon Credit Trading

#### create-carbon-credit-listing
```clarity
(create-carbon-credit-listing 
    (airline-id uint) 
    (credit-amount uint) 
    (price-per-credit uint)
    (listing-duration-blocks uint)
    (verification-hash (buff 32)))
```
Creates a marketplace listing to sell carbon credits.

**Requirements:**
- Airline must have sufficient credit balance
- Credits are locked until listing expires or sells out

#### execute-credit-purchase
```clarity
(execute-credit-purchase (listing-id uint) (purchase-amount uint) (buyer-airline-id uint))
```
Purchases carbon credits from an active marketplace listing.

**Process:**
1. Transfers STX payment to seller
2. Updates listing availability
3. Credits buyer airline's inventory

### Compliance Management

#### establish-compliance-monitoring-period
```clarity
(establish-compliance-monitoring-period 
    (period-duration-blocks uint)
    (emission-limit-per-flight uint)
    (excess-penalty-rate uint))
```
Creates a new regulatory compliance period.

**Access:** Contract administrator only

#### perform-airline-compliance-assessment
```clarity
(perform-airline-compliance-assessment (airline-id uint) (period-id uint))
```
Assesses airline compliance for a specific period and calculates penalties if applicable.

**Returns:**
- Total excess emissions
- Calculated penalty amount
- Compliance status

#### process-compliance-penalty-payment
```clarity
(process-compliance-penalty-payment (airline-id uint) (period-id uint))
```
Processes STX payment for regulatory penalties.

#### apply-credits-for-compliance-offset
```clarity
(apply-credits-for-compliance-offset (airline-id uint) (period-id uint) (credit-amount uint))
```
Uses carbon credits to offset excess emissions and achieve compliance.

### Administrative Functions

#### update-carbon-credit-pricing
```clarity
(update-carbon-credit-pricing (new-price-micro-stx uint))
```
Updates the platform-wide carbon credit reference price.

**Access:** Contract administrator only

## Read-Only Functions

### Data Retrieval

- `fetch-airline-information`: Get complete airline registration details
- `fetch-flight-emission-record`: Retrieve flight emission data
- `fetch-market-listing-details`: Get marketplace listing information
- `fetch-airline-credit-balance`: Check airline's carbon credit inventory
- `fetch-compliance-period-details`: Get compliance period configuration
- `fetch-compliance-assessment-record`: Retrieve compliance assessment results
- `fetch-sustainability-commitments`: Get airline's emission reduction targets
- `fetch-offset-project-details`: Retrieve carbon offset project information
- `fetch-total-flight-count`: Get total number of recorded flights
- `fetch-total-airline-count`: Get total number of registered airlines
- `fetch-current-carbon-price`: Get current carbon credit price

### Analytics

#### fetch-airline-performance-metrics
```clarity
(fetch-airline-performance-metrics (airline-id uint))
```
Returns comprehensive performance metrics including:
- Average emissions per flight
- Environmental rating
- Total flights and emissions

#### calculate-emission-cost-estimate
```clarity
(calculate-emission-cost-estimate (emissions-amount-kg uint))
```
Calculates estimated cost for a given emission quantity based on current pricing.

## Error Codes

- `u100`: ERR-UNAUTHORIZED-ACCESS - Caller lacks required permissions
- `u101`: ERR-RESOURCE-NOT-FOUND - Requested resource does not exist
- `u102`: ERR-INVALID-INPUT-DATA - Input validation failed
- `u103`: ERR-PERMISSION-DENIED - Operation not permitted
- `u104`: ERR-DUPLICATE-ENTRY - Resource already exists
- `u105`: ERR-INSUFFICIENT-CREDITS - Not enough carbon credits available
- `u106`: ERR-LISTING-EXPIRED - Marketplace listing has expired
- `u107`: ERR-INVALID-OPERATION - Operation cannot be performed
- `u108`: ERR-TEXT-TOO-SHORT - Text input too short
- `u109`: ERR-VALUE-OUT-OF-RANGE - Numeric value outside acceptable range

## Calculations

### CO2 Emissions
Carbon dioxide emissions are calculated using the aviation industry standard:
```
CO2 (kg) = Fuel Consumed (liters) × 2.64
```

### Environmental Rating
Airlines receive a performance rating (0-100) based on average emissions per flight:
```
Rating = 100 - (Average Emissions per Flight / 100)
```
Capped at 0 for flights exceeding 5,000 kg average emissions.

### Compliance Assessment
```
Emission Allowance = Flight Count × Maximum Emissions per Flight
Excess Emissions = Total Emissions - Emission Allowance
Penalty = Excess Emissions × Penalty Rate per kg
```

## Security Features

- Role-based access control with airline administrators and employees
- Contract administrator oversight for verification and compliance functions
- Validation checks on all input parameters
- Prevention of unauthorized credit trading
- Secure STX payment transfers for marketplace transactions

## Usage Example

### Registering an Airline and Recording Emissions

1. Register airline:
```clarity
(contract-call? .aviation-carbon register-new-airline "Global Airways" "GLA")
```

2. Authorize employee:
```clarity
(contract-call? .aviation-carbon authorize-employee-access u1 'SP2...PILOT)
```

3. Record flight emissions:
```clarity
(contract-call? .aviation-carbon submit-flight-emission-record 
    u1 "GLA123" "JFK" "LAX" u4000 u15000 u180)
```

4. Set sustainability targets:
```clarity
(contract-call? .aviation-carbon establish-emission-reduction-targets 
    u1 u30 u2030 u2024 u5000000)
```