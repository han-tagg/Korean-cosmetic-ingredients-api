# Korean-cosmetic-ingredients-api
REST API for Korean Cosmetic Ingredients & Global Regulation Data (INCI, MFDS, EU CosIng)

# 🇰🇷 K-Beauty Cosmetic Ingredients API

> Access **21,692 Korean cosmetic ingredients** and **more than 31,000 regulation records across 10 countries** with INCI names, CAS numbers, Korean translations, and regulatory compliance data from official government sources.

[![Available on RapidAPI](https://img.shields.io/badge/RapidAPI-Available-0055DA?style=for-the-badge&logo=rapidapi)](https://rapidapi.com/han8212/api/k-beauty-cosmetic-ingredients)
[![API Status](https://img.shields.io/badge/Status-Online-brightgreen?style=for-the-badge)]()
[![API Version](https://img.shields.io/badge/Version-3.7.1-blue?style=for-the-badge)]()
[![License](https://img.shields.io/badge/License-Commercial-orange?style=for-the-badge)]()

---

## 📌 What is this?

If you're building cosmetic apps, formulation tools, or compliance systems for global markets, you've probably struggled with:

- Korean government sites only in Korean
- Regulation data scattered across multiple countries' agencies
- PDF documents instead of structured data
- No single API for cross-country regulatory comparison

**This API solves all of that.**

We've compiled and translated cosmetic ingredient data from official government sources:

| Source | Description | Data |
|--------|-------------|------|
| **MFDS** | Ministry of Food and Drug Safety, data.go.kr dataset 15111774 | 21,692 ingredient records: Korean and INCI names, definitions, synonyms, CAS numbers |
| **EU CosIng** | European Commission (© European Union, CC BY 4.0) | EC numbers, functions, and CAS numbers missing from the MFDS data |
| **MFDS** | Ministry of Food and Drug Safety | 31,000+ regulation records across 10 countries |

### 🌍 Countries Covered

| Country | Regulation Records (as of January 2027) |
|---------|-------------------|
| EU | 5,428 |
| ASEAN | 4,907 |
| China | 4,201 |
| South Korea | 4,281 |
| Brazil | 4,186 |
| Argentina | 4,188 |
| Taiwan | 2,192 |
| Canada | 1,962 |
| Japan | 387 |
| USA | 112 |

---

## ✨ Features

### 🔍 Multiple Search Methods
- **INCI Name Search** — International standard ingredient names
- **CAS Number Search** — Chemical Abstracts Service registry numbers
- **Korean Name Search** — Native Korean ingredient names (한글명)
- **Partial Text Search** — Find ingredients containing your query (PRO+)

### 🌍 Country-Specific Regulation Data (NEW in v3.0)
- **Prohibited / Restricted status** per country
- **Restriction conditions** — concentration limits, product type restrictions, usage warnings
- **Official notice ingredient names** per country's regulatory body
- **Filter by country** — get only the regulations you need

### 📋 Comprehensive Ingredient Fields
- INCI names (International Nomenclature of Cosmetic Ingredients)
- CAS numbers & EC numbers
- Korean names (한글명)
- Cosmetic purposes/functions
- Regulatory status calculated from all 10 markets: Prohibited, Restricted, Restricted / Prohibited or Not Listed
- Restriction limits and conditions
- MFDS classification
- Origin definitions and regulatory notes

### ⚡ Developer-Friendly
- RESTful JSON API
- Fast response times (<50ms average)
- Pagination support
- Tiered access for different needs
- Both `q` and `query` parameter names supported

---

## 🆚 Why This API?

### Not Another "Safety Score" API

Many cosmetic APIs focus on consumer-facing hazard scores and AI-generated safety ratings.
**This API is different.**

We provide **official regulatory data** that businesses actually need:

| Need | Consumer APIs | This API |
|------|---------------|----------|
| "Can I legally sell this in Korea?" | ❌ | ✅ |
| "Is this ingredient banned in the EU?" | ❌ | ✅ |
| "What's the max concentration allowed in China?" | ❌ | ✅ |
| "How do regulations differ across countries?" | ❌ | ✅ |
| "What are the MFDS restrictions?" | ❌ | ✅ |

### Built for Professionals

- ✅ Cosmetic formulators checking multi-country compliance
- ✅ Regulatory consultants auditing products for global markets
- ✅ Manufacturers preparing for Korea / EU / China market entry
- ✅ Export companies verifying ingredient legality across regions
- ✅ Beauty app developers building ingredient scanners

### Official Government Sources

No AI guesswork. No estimated scores. Direct from:
- **MFDS** (Ministry of Food and Drug Safety) — Korea's FDA equivalent. Regulatory data for Korea and nine export markets as compiled by MFDS (nedrug.mfds.go.kr and data.go.kr dataset 15111772), with corrections from official legal texts for Korea, the EU and the US. Ingredient records from MFDS (data.go.kr dataset 15111774) and the European Commission CosIng database (© European Union, CC BY 4.0).
- **EU CosIng** — EU regulatory entries still come from the MFDS data. CosIng is used only for ingredient records: EC numbers, functions, and CAS numbers the MFDS data lacks.

---

## 🚀 Quick Start

### Get your API Key
1. Sign up at [RapidAPI](https://rapidapi.com/han8212/api/k-beauty-cosmetic-ingredients)
2. Subscribe to a plan (Free tier available)
3. Copy your API key

### Python
```python
import requests

headers = {
    "X-RapidAPI-Key": "YOUR_API_KEY",
    "X-RapidAPI-Host": "k-beauty-cosmetic-ingredients.p.rapidapi.com"
}

# Search by INCI name
response = requests.get(
    "https://k-beauty-cosmetic-ingredients.p.rapidapi.com/v1/ingredient/inci",
    headers=headers,
    params={"q": "retinol"}
)
print(response.json())

# Get country-specific regulations (PRO+)
response = requests.get(
    "https://k-beauty-cosmetic-ingredients.p.rapidapi.com/v1/ingredient/9/regulations",
    headers=headers,
    params={"country": "EU"}
)
print(response.json())
```

### JavaScript (fetch)
```javascript
const headers = {
  'X-RapidAPI-Key': 'YOUR_API_KEY',
  'X-RapidAPI-Host': 'k-beauty-cosmetic-ingredients.p.rapidapi.com'
};

// Search by INCI name
const search = await fetch(
  'https://k-beauty-cosmetic-ingredients.p.rapidapi.com/v1/ingredient/inci?q=retinol',
  { headers }
);
console.log(await search.json());

// Get country-specific regulations (PRO+)
const regs = await fetch(
  'https://k-beauty-cosmetic-ingredients.p.rapidapi.com/v1/ingredient/9/regulations?country=EU',
  { headers }
);
console.log(await regs.json());
```

### cURL
```bash
# Search by INCI name
curl "https://k-beauty-cosmetic-ingredients.p.rapidapi.com/v1/ingredient/inci?q=retinol" \
  -H "X-RapidAPI-Key: YOUR_API_KEY" \
  -H "X-RapidAPI-Host: k-beauty-cosmetic-ingredients.p.rapidapi.com"

# Get country-specific regulations (PRO+)
curl "https://k-beauty-cosmetic-ingredients.p.rapidapi.com/v1/ingredient/9/regulations?country=EU" \
  -H "X-RapidAPI-Key: YOUR_API_KEY" \
  -H "X-RapidAPI-Host: k-beauty-cosmetic-ingredients.p.rapidapi.com"
```

### Example Responses

**Ingredient Search:**
```json
{
  "success": true,
  "count": 1,
  "data": [
    {
      "code": 5489,
      "inci_name": "Retinol",
      "kr_name": "레티놀",
      "cas_numbers": "11103-57-4, 68-26-8",
      "purposes": "SKIN CONDITIONING - MISCELLANEOUS",
      "regulation_status": "Restricted"
    }
  ]
}
```

**Regulation Lookup:**
```json
{
  "success": true,
  "ingredient": {
    "code": 9,
    "kr_name": "리날룰",
    "inci_name": "Linalool",
    "regulation_status": "Restricted"
  },
  "count": 1,
  "available_countries": ["한국", "EU", "중국", "미국", "일본", "아세안"],
  "data": [
    {
      "country": "EU",
      "regulate_type": "제한",
      "notice_ingr_name": "1,6-Octadien-3-ol, 3,7-dimethyl-",
      "proviso": null,
      "limit_condition": null,
      "source_type": "limit",
      "country_code": "EU",
      "record_source": "MFDS",
      "legal_basis": null
    }
  ],
  "result_status": "listed",
  "markets_listed": ["EU"],
  "markets_outside_plan": 2
}
```

---

## 📡 API Endpoints

### Search Endpoints

| Endpoint | Method | Description | Tiers |
|----------|--------|-------------|-------|
| `/v1/ingredient/inci?q=` | GET | Search by INCI name (starts with) | All |
| `/v1/ingredient/cas?q=` | GET | Search by CAS number (starts with) | All |
| `/v1/ingredient/kr?q=` | GET | Search by Korean name (starts with) | All |
| `/v1/ingredient/search?q=&field=` | GET | Partial text search (contains) | PRO+ |
| `/v1/ingredient/status?s=&page=` | GET | List by regulatory status (all 10 markets combined) | All |
| `/v1/ingredient/{code}` | GET | Get single ingredient by code | All |
| `/v1/ingredient/{code}/regulations` | GET | Get country-specific regulations | PRO+ (BASIC: market count) |

### Utility Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/v1/stats` | GET | Database statistics |
| `/health` | GET | Health check |

### Query Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `q` or `query` | Search query (min 2 chars) | `q=retinol` |
| `field` | Search field for `/search` | `field=inci`, `field=kr`, `field=cas`, `field=all` |
| `s` | Status across all 10 markets for `/status` | `s=Prohibited`, `s=Restricted`, `s=Restricted / Prohibited`, `s=Not Listed` |
| `country` | Country filter for `/regulations` | `country=EU`, `country=한국` |
| `page` | Page number for pagination | `page=1` |

---

## 💰 Pricing

| Feature | BASIC (Free) | PRO ($29/mo) | ULTRA ($79/mo) | MEGA ($199/mo) |
|---------|--------------|--------------|----------------|----------------|
| **Monthly Requests** | 300 | 10,000 | 25,000 | 80,000 |
| **Results per Request** | 10 | 30 | 50 | 50 |
| **Exact Search** | ✅ | ✅ | ✅ | ✅ |
| **Partial Search** | ❌ | ✅ | ✅ | ✅ |
| **Core Fields** | ✅ | ✅ | ✅ | ✅ |
| **Restriction Limits** | ❌ | ✅ | ✅ | ✅ |
| **Regulation Countries** | Market count only | KR, EU, CN, US, JP, ASEAN (6), 300 ingredients/mo | Same 6, no ingredient limit | All 10 |
| **Detailed Conditions** | ❌ | ❌ | ✅ | ✅ |
| **Origin Definitions** | ❌ | ❌ | ✅ | ✅ |

---

## 💡 Use Cases

### 🧪 Cosmetic Formulators
Check ingredient regulatory status across multiple countries before formulating. Instantly verify if an ingredient is prohibited in the EU, restricted in China, or requires specific concentration limits in Korea.

### 📋 Regulatory Consultants
Speed up multi-country compliance audits with instant access to regulation data for 10 countries. No more manual searches through different government sites in different languages.

### 🏭 Contract Manufacturers
Validate customer formulations against regulations in target export markets. Provide compliance reports covering Korea, EU, China, ASEAN, and more.

### 📱 K-Beauty App Developers
Build ingredient scanner apps with real regulatory data, not just safety scores. Show users which countries restrict each ingredient.

### 🔬 Research & Development
Explore ingredient options filtered by regulatory status across countries. Find alternatives that are compliant in all your target markets.

---

## 📊 Database Statistics

| Metric | Value (as of January 2027) |
|--------|-------|
| Total Ingredients | 21,692 |
| Regulation Records | 31,000+ (about 6,900 linked to an ingredient) |
| Countries Covered | 10 |
| Prohibited Ingredients | 116 |
| Restricted Ingredients | 927 |
| Restricted / Prohibited Ingredients | 331 |
| Not Listed | 20,318 |
| Data Sources | MFDS, EU CosIng |
| Languages | English, Korean |
| Update Frequency | Regulatory data: checked daily against the MFDS source. Ingredient records: not updated automatically |
| API Version | 3.7.1 |

---

## 🔗 Links

- **API on RapidAPI:** [K-Beauty Cosmetic Ingredients](https://rapidapi.com/han8212/api/k-beauty-cosmetic-ingredients)
- **Blog:** [Decoded Korea](https://www.decodedkorea.org)
- **Support:** Contact via RapidAPI messaging

---

## ⚠️ Disclaimer

This API provides data for **reference purposes only**. It is not legal or regulatory advice.

- Data is sourced from MFDS (Korea's Ministry of Food and Drug Safety) and the European Commission CosIng database
- International regulation data is provided as reference and may not reflect the latest updates from each country's regulatory body
- Regulatory classification may vary by product type and usage context
- Always verify with official regulatory publications before making compliance decisions
- The provider is not liable for errors or damages arising from use of this data
- Changes to CosIng data: only the CAS number, EC number and function fields are used. Values are matched to our ingredient records by INCI name, split into single values and joined with commas. For CAS numbers, MFDS values are used first and CosIng values fill the rest. Function names are kept as CosIng spells them.

---

## 📄 Terms of Use

1. API access is for your own applications and services
2. Do not resell or redistribute raw data
3. Respect rate limits
4. API abuse may result in access termination

---

## 🏷️ Keywords

`k-beauty` `Korean-cosmetics` `cosmetic-ingredients` `cosmetic-regulations` `inci` `cas-number` `skincare` `beauty-api` `ingredient-database` `cosmetic-compliance` `cosing` `mfds` `eu-cosmetics` `cosmetic-formulation` `regulatory-data` `global-cosmetic-regulation` `ingredient-safety` `cosmetic-restriction`

---

<p align="center">
  <b>Built for developers who build for beauty 💄</b>
</p>

<p align="center">
  <a href="https://rapidapi.com/han8212/api/k-beauty-cosmetic-ingredients">
    <img src="https://img.shields.io/badge/Get%20API%20Key-RapidAPI-0055DA?style=for-the-badge&logo=rapidapi" alt="Get API Key">
  </a>
</p>
