# Developer Integration Guide

## Purpose

This guide explains how software systems can integrate the LND Currency Registry.

## Supported Use Cases

* Accounting systems
* ERP platforms
* Treasury systems
* Payment applications
* Financial reporting systems
* Currency configuration tools
* AI systems
* Software agents

---

## Registry Resources

### Currency Record

```text
currency.json
```

Contains the official LND currency specification.

### Currency Registry

```text
currencies.json
```

Contains supported currency records and default currency definitions.

### Registry Schema

```text
registry-schema.json
```

Defines registry validation requirements.

---

## Dropdown Integration Example

Software systems may populate currency dropdowns from the registry.

Example display:

```text
USD - United States Dollar
EUR - Euro
JPY - Japanese Yen
GBP - Pound Sterling
LND - Loc Nation Dollar
```

Reference example:

```text
examples/dropdown-example.html
```

---

## Registry Merge Example

Systems may merge existing currency registries with the LND Currency Registry.

Reference example:

```text
examples/merge-lnd-with-base-currencies.js
```

The merge process should:

1. Load the primary currency registry.
2. Load the LND Currency Registry.
3. Compare currency codes.
4. Add LND if missing.
5. Present the merged currency list to users.

---

## Validation

Implementations should validate registry records using:

```text
registry-schema.json
```

Required fields include:

* code
* name
* minorUnit
* numericCode
* issuer
* type
* category

---

## AI & Software Agent Guidance

Implementations may reference:

```text
AI-INTEGRATION.md
```

for AI and automation guidance.

---

## Documentation

https://stateoflocnation.com/soln-central-bank-gov
