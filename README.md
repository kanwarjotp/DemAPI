# Dem API

An API to access Democracy Indicators for countries, data sourced from [V-DEM dataset](https://v-dem.net/data/the-v-dem-dataset/).

# Proposed Uses

1. A standalone API for ad-hoc queries by data analysts/journalists concerned with Democratic Analytics.
2. A service API for software developer's building application concerned with Democratic Data - but unable/unwilling to store the entire datasets onboard their application.

# Initial Endpoints

## /[country]-[year]

Accessing the /country-year endpoint with /India-2025 return a JSON payload with the following information

```JSON
{
  "country": "India",
  "year": 2025,
  "Electoral democracy index": ,
  "Liberal democracy index": ,
  "Participatory democracy index": ,
  "Deliberative democracy index": ,
  "Deliberative democracy index": ,
  "Source": 
}
```

If country not found:
```JSON
{
  "country": "Not Found"
}
```

If year not found:
```JSON
{
  "year": "Not Found"
}
}
```

## /define-[index_name]-[number]

Returns the definition for the 5 (if number is NOT SPECIFIED) closest indicators with the given query index name, returns "Not Found" if specified index is not found in the codebook.

For ex. If searching /define-egaldem-1
```JSON
{
  "Egalitarian democracy index": {
  "Clarification": "The egalitarian principle of democracy holds that material and immaterialinequalities inhibit the exercise of formal rights and liberties, and diminish the ability of citizens from all social groups to participate. Egalitarian democracy is achieved when 1 rights and freedoms of individuals are protected equally across all social groups; and 2 resources are distributed equally across all social groups; 3 groups and individuals enjoy equal access to power. To make it a measure of egalitarian democracy, the index also takes the level of electoral democracy into account.", 
    "Scale": "Interval, from low to high (0-1)",
    ""
  }
}

```
