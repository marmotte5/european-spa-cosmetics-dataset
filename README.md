# European Spa & Organic Cosmetics Brands Database

A comprehensive, curated database of professional spa and organic cosmetics brands across Europe.

## 📊 Dataset Overview

- **Total Brands**: 130+ brands
- **Countries Covered**: 18 European countries + selected international brands with European presence
- **Categories**: Professional Spa, Organic Cosmetics, Luxury Skincare, Aromatherapy, Natural Beauty
- **Formats**: JSON, CSV
- **License**: CC0-1.0 (Public Domain)

## 🎯 Use Cases

This dataset is valuable for:

- **Market Research**: Understanding the European spa and organic cosmetics landscape
- **Competitive Analysis**: Identifying brands by category, certification, or professional grade
- **Data Science Projects**: Training ML models on cosmetics industry data
- **Business Intelligence**: Mapping brand positioning and market segments
- **Academic Research**: Studying trends in organic and professional beauty products

## 📁 Files

- `european-spa-brands.json` - Complete dataset with full brand information
- `european-spa-brands.csv` - Simplified tabular format for spreadsheet/ML use
- `README.md` - This file
- `CONTRIBUTING.md` - Guidelines for contributions
- `LICENSE` - CC0 1.0 Universal

## 🏷️ Data Fields

### JSON Format
```json
{
  "name": "Brand Name",
  "country": "France",
  "region": "Western Europe",
  "category": "Professional Spa",
  "subcategory": "Massage Oils & Body Care",
  "products": ["Product Type 1", "Product Type 2"],
  "certifications": ["Organic", "Ecocert"],
  "professional_grade": true,
  "founded": 2000,
  "website": "https://example.com",
  "description": "Brief brand description"
}
```

### CSV Format
Simple comma-separated format with pipe-delimited (`|`) lists for multi-value fields like certifications.

## 🌍 Geographic Distribution

The dataset includes brands from:

- **Western Europe**: France, UK, Germany, Switzerland, Austria, Ireland, Netherlands, Belgium
- **Southern Europe**: Italy, Spain, Portugal, Greece
- **Northern Europe**: Sweden, Denmark, Norway, Finland
- **Eastern Europe**: Hungary, Poland, Czech Republic
- **International**: Selected brands from Australia, South Africa, USA with strong European presence

**Note**: France is intentionally over-represented as it is the global leader in cosmetics and spa products.

## 📋 Categories

### Professional Spa
Brands offering treatments and products for professional spa use, including massage therapists, wellness centers, and beauty institutes.

### Organic & Natural
Certified organic brands (Ecocert, Cosmos, Natrue, etc.) and natural cosmetics focusing on botanical ingredients.

### Luxury Skincare
High-end brands offering premium spa treatments and luxury beauty products.

### Dermo-cosmetics
Pharmaceutical-grade skincare brands, often using thermal waters or dermatological formulations.

### Marine & Thalassotherapy
Brands specializing in seaweed, marine extracts, and thalassotherapy treatments.

### Aromatherapy
Essential oil-based brands focusing on aromatherapeutic spa treatments.

## 🔍 Example Queries

### Find all organic-certified professional spa brands
```python
import json

with open('european-spa-brands.json') as f:
    data = json.load(f)

organic_pro = [
    brand for brand in data['brands']
    if brand['professional_grade'] 
    and any(cert in ['Organic', 'Ecocert', 'Cosmos Organic'] 
            for cert in brand['certifications'])
]
```

### Get all French brands by category
```python
from collections import Counter

french_brands = [b for b in data['brands'] if b['country'] == 'France']
categories = Counter(b['category'] for b in french_brands)
```

### Filter brands by region
```python
western_europe = [b for b in data['brands'] if b['region'] == 'Western Europe']
```

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Ways to contribute:
- Add missing brands (with sources)
- Update brand information
- Fix errors or outdated data
- Improve documentation

## 📚 Data Sources

Information compiled from:
- European cosmetics industry directories and trade associations
- Organic certification databases (Ecocert, Cosmos, Natrue, etc.)
- Professional spa associations and networks
- Public business registries and company websites
- Industry publications and market research reports

## ⚖️ Disclaimer

This dataset is a community-curated compilation of publicly available information about European cosmetics brands.

- Brand names are used for informational purposes only
- No endorsement or affiliation is implied
- All brand names and trademarks belong to their respective owners
- Information is provided as-is for research and educational purposes
- Brands are listed in no particular order and listing does not imply ranking
- While we strive for accuracy, information may become outdated - always verify with official brand sources

If you are a brand owner and wish to update or remove your listing, please open an issue.

## 📄 License

This dataset is released under **CC0 1.0 Universal (Public Domain)**. 

You are free to:
- Copy, modify, and distribute the data
- Use the data for commercial purposes
- Use the data without attribution (though attribution is appreciated)

See [LICENSE](LICENSE) for full legal text.

## 🔗 Related Resources

- [European Cosmetics Association (Cosmetics Europe)](https://cosmeticseurope.eu/)
- [Ecocert - Organic Certification](https://www.ecocert.com/)
- [Cosmos Standard - Organic and Natural Cosmetics](https://cosmos-standard.org/)
- [NaTrue - Natural and Organic Cosmetics](https://www.natrue.org/)

## 📊 Statistics

```
Total Brands: 130+
├── Professional Grade: 65%
├── Organic/Natural Certified: 30%
├── Founded before 2000: 55%
└── Founded after 2000: 45%

Top 5 Countries:
1. France: ~45 brands
2. United Kingdom: ~12 brands
3. Germany: ~10 brands
4. Switzerland: ~8 brands
5. Italy: ~7 brands
```

## 📮 Contact

For questions, suggestions, or data corrections:
- Open an issue on GitHub
- Submit a pull request
- Check [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines

---

**Last Updated**: April 2026  
**Version**: 1.0.0  
**Maintainer**: Community-driven open data project
