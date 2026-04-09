# Contributing to European Spa & Cosmetics Brands Database

Thank you for your interest in contributing to this dataset! This guide will help you make effective contributions.

## 🎯 What We're Looking For

### ✅ Good Contributions

- **Missing brands**: European brands that fit our scope (professional spa, organic cosmetics, natural beauty)
- **Updated information**: Corrections to outdated brand data (mergers, rebranding, new certifications)
- **New certifications**: Recently obtained organic/natural certifications
- **Improved descriptions**: More accurate or detailed brand descriptions
- **Data corrections**: Fixing typos, wrong founding dates, broken URLs
- **Better categorization**: More accurate category/subcategory assignments

### ❌ Out of Scope

- Mass-market retail brands without spa/professional focus
- Brands exclusively sold outside Europe
- Individual product listings (this is a brand-level database)
- Brands with no verifiable web presence
- Promotional or marketing content

## 📝 Contribution Guidelines

### Adding a New Brand

1. **Verify the brand exists** and has an official website
2. **Check it's not already listed** (search both JSON and CSV files)
3. **Ensure it fits our scope**:
   - European brand OR significant European spa presence
   - Professional spa, organic, luxury, or natural cosmetics focus
   - Verifiable information available

4. **Gather accurate information**:
   - Official brand name (as used on their website)
   - Country of origin
   - Category and subcategory
   - Certifications (with sources)
   - Professional grade status
   - Founding year (if publicly available)
   - Official website URL

5. **Format your contribution**:

```json
{
  "name": "Brand Name",
  "country": "Country",
  "region": "Western/Southern/Northern/Eastern Europe",
  "category": "Main Category",
  "subcategory": "Specific Focus",
  "products": ["Product Type 1", "Product Type 2"],
  "certifications": ["Certification 1", "Certification 2"],
  "professional_grade": true/false,
  "founded": YYYY or null,
  "website": "https://official-website.com",
  "description": "Concise 1-2 sentence description in your own words"
}
```

### Updating Existing Brands

1. **State the change** clearly in your PR description
2. **Provide sources** for factual updates (website, press release, certification database)
3. **Update both JSON and CSV** files if applicable

### Description Guidelines

**DO**:
- Write in your own words
- Focus on brand positioning and specialization
- Mention key differentiators (ingredients, philosophy, heritage)
- Keep it factual and neutral
- Limit to 1-2 sentences (150 characters max)

**DON'T**:
- Copy marketing text from brand websites
- Use promotional language ("the best", "revolutionary")
- Include prices or specific product names
- Make unverified claims

**Good Example**:
> "French professional spa brand using essential oils and phyto-aromatic formulations for spa treatments"

**Bad Example**:
> "The world's leading revolutionary spa brand that transforms your skin with our exclusive patented miracle formula"

## 🔍 Verification Process

All contributions are reviewed for:

1. **Accuracy**: Information matches official sources
2. **Neutrality**: Description is factual, not promotional
3. **Completeness**: All required fields provided
4. **Formatting**: Consistent with existing entries
5. **Scope**: Brand fits dataset criteria

## 📚 Helpful Resources

### Finding Brand Information

- **Official websites**: Most reliable source for current data
- **Certification databases**:
  - [Ecocert certification search](https://www.ecocert.com/)
  - [Cosmos certified brands](https://cosmos-standard.org/)
  - [NaTrue certification](https://www.natrue.org/)
- **Business registries**: For founding dates and legal information
- **Industry associations**: Cosmetics Europe, professional spa networks

### Categories Reference

**Professional Spa**: Babor, Sothys, Elemis, Comfort Zone  
**Organic/Natural**: Melvita, Weleda, Dr. Hauschka, Patyka  
**Luxury**: Sisley, La Prairie, Valmont  
**Dermo-cosmetics**: La Roche-Posay, Bioderma, Avène  
**Marine/Thalasso**: Phytomer, Thalgo, Algotherm  
**Aromatherapy**: Decléor, Aromatherapy Associates

## 🚀 Submission Process

### Option 1: Pull Request (Preferred)

1. Fork the repository
2. Create a new branch (`git checkout -b add-brand-name`)
3. Make your changes to both JSON and CSV files
4. Commit with a clear message (`git commit -m "Add [Brand Name] - [Country]"`)
5. Push to your fork (`git push origin add-brand-name`)
6. Open a Pull Request with:
   - Clear title: "Add [Brand Name]" or "Update [Brand Name]"
   - Description of changes
   - Sources/verification links

### Option 2: Issue

If you're not comfortable with Git:

1. Open a new issue
2. Use the template: "Brand Addition Request" or "Data Update"
3. Provide all brand information
4. Include sources/links for verification

## ✅ Review Timeline

- **Simple additions**: Usually reviewed within 3-5 days
- **Complex changes**: May take up to 2 weeks
- **Large contributions**: Reviewed in batches monthly

## 🏆 Recognition

Contributors are acknowledged in:
- Git commit history
- CONTRIBUTORS.md file (for significant contributions)
- Dataset changelog

## ⚠️ Important Notes

### Copyright & Trademarks

- Brand names can be used factually
- Write all descriptions in your own words
- Don't copy brand website text
- Don't use brand logos/images

### Data Quality

- Accuracy > Quantity: Better to have fewer verified brands than many questionable ones
- When in doubt, cite your source
- "Unknown" is better than guessing

### Conflicts of Interest

- If you work for/own a brand: Disclose this in your PR
- Keep descriptions neutral even for your own brand
- Community review applies equally to all submissions

## 💬 Questions?

- Check existing issues for similar questions
- Open a new issue with the "question" label
- Be specific about what you need help with

## 📜 Code of Conduct

- Be respectful and professional
- Focus on data quality and accuracy
- No promotional or marketing content
- Assume good faith in discussions
- Follow the community guidelines

---

Thank you for helping improve this dataset! 🙏

Every contribution, no matter how small, helps create a more comprehensive resource for the cosmetics industry research community.
