# Fuel Stations Dataset (`fuel-stations-dataset`)

A structured dataset of major European and Romanian fuel station chains, their commercial fuel products, available fuel types, and transparent brand logos — matching the architecture of `car-specs-dataset` and `car-tires-dataset`.

## Dataset Overview

- **Brands:** 18
- **Fuel products:** 119

## Repository Structure

```text
fuel-stations-dataset/
├── data/
│   └── <brand>/
│       └── fuels.json     # Countries & commercial fuel products per brand
├── logos/                 # Transparent brand logos (<brand>.png, height 256px)
├── index.json             # Fast lookup index: brand → { name, path, logo, countries, fuelTypes }
├── manifest.json          # Dataset summary stats & brand list
└── README.md
```

## Brands & Fuels (18 brands)

### Aral (`aral`) — DE, LU
Aral Super 95 E10, Aral Ultimate 102, Aral Diesel, Aral Ultimate Diesel, Autogas (LPG), AdBlue, Aral pulse

### AVIA (`avia`) — DE, CH, FR, NL, AT, ES, PL, IT, CZ, HU, RS
AVIA Super 95, AVIA Super Plus 98, AVIA Diesel, AVIA Gold Diesel, LPG, AdBlue

### BP (`bp`) — GB, DE, AT, PL, NL, ES, PT, CH
BP Regular 95, BP Ultimate 98, BP Diesel, BP Ultimate Diesel, LPG, AdBlue, bp pulse

### Circle K (`circle_k`) — SE, NO, DK, PL, EE, LV, LT, IE
miles 95, milesPLUS 98, miles Diesel, milesPLUS Diesel, LPG, AdBlue, Circle K Charge

### Eni (`eni`) — IT, AT, DE, CH, ES, FR, CZ, SK, SI
Eni Super 95, Eni Blue Super+ 100, Eni Diesel, Eni Diesel+, GPL, Metano (CNG), AdBlue

### Esso (`esso`) — GB, DE, FR, IT, BE, NL, NO, CA, US
Esso Synergy Regular 95, Esso Synergy Supreme+ 98/99, Esso Synergy Diesel, Esso Synergy Supreme+ Diesel, LPG, AdBlue

### Gazprom (`gazprom`) — RO, BG, RS, BA
Petrol 95, G-Drive 100, Diesel, G-Drive Diesel, GPL, AdBlue

### Lukoil (`lukoil`) — RO, BG, MD, RS, HR, BE, NL
Euroluk 95, Ecto Plus 95, Ecto Sport 98, Euro L Diesel, Ecto Diesel, GPL, AdBlue

### MOL (`mol`) — HU, RO, SK, CZ, HR, SI, RS, PL
EVO 95, EVO 100 Plus, EVO Diesel, EVO Diesel Plus, LPG, AdBlue, MOL Plugee

### OMV (`omv`) — AT, RO, DE, HU, SK, CZ, BG, RS, SI, HR
OMV MaxxMotion 95, OMV MaxxMotion 100plus, OMV Diesel, OMV MaxxMotion Diesel, LPG, AdBlue, eMotion EV

### ORLEN (`orlen`) — PL, DE, CZ, SK, AT, LT, HU
EFECTA 95, VERVA 98, EFECTA Diesel, VERVA ON, LPG, AdBlue, ORLEN Charge

### Petrom (`petrom`) — RO, MD
Standard 95, Extra 99, Standard Diesel, Extra Diesel, GPL Auto, AdBlue

### Q8 (`q8`) — IT, BE, NL, LU, DK, SE
Q8 Super 95, Q8 Hi Perform 100, Q8 Diesel, Q8 Hi Perform Diesel, LPG, AdBlue

### Repsol (`repsol`) — ES, PT
Efitec 95, Efitec 98, Diesel e+, Diesel e+10, AutoGas (GLP), AdBlue, Waylet EV

### Rompetrol (`rompetrol`) — RO, BG, GE, MD
Efix Benzina 95, EfixS Benzina 98, Efix Motorina 51, EfixS Motorina 55, GPL Auto, AdBlue

### Shell (`shell`) — DE, NL, GB, FR, AT, HU, PL, CZ, BG, IT, ES
Shell FuelSave 95, Shell V-Power Racing, Shell FuelSave Diesel, Shell V-Power Diesel, LPG / Autogas, AdBlue, Shell Recharge

### SOCAR (`socar`) — RO, AZ, CH, AT, UA, GE
Nano 95, Nano 98, Nano Diesel, Nano Super Diesel, GPL, AdBlue

### TotalEnergies (`totalenergies`) — FR, BE, DE, NL, LU, GB, ES, IT
Sans Plomb 95-E10, Excellium 98, Diesel, Excellium Diesel, GPL, AdBlue, TotalEnergies Charge
