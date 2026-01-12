# Document Generator

A simple, browser-based tool for generating sample income documents for testing purposes.

## Features

Generate three types of documents:
- **Paystubs** - With customizable pay periods and automatic deduction calculations
- **Social Security Award Letters** - Simplified for quick income testing
- **1040 Tax Returns** - With automatic tax calculations

## Quick Start

1. Open `index.html` in any modern web browser
2. Select a document type from the tabs
3. Enter the required information (name and income amount)
4. Click generate and download your PDFs

## Optimized for Income Testing

For affordable housing applications and income limit testing, the Social Security and Tax Return forms are simplified:

- **Only 2 required fields**: Name and income amount
- **Auto-filled defaults**: Address, SSN, dates, and other details are automatically generated
- **Realistic data**: All defaults look legitimate for testing purposes

## Important Notice

⚠️ **For legitimate purposes only** (personal records, testing, education). All generated documents are marked as "SAMPLE" and include watermarks. Using falsified documents for loans, rentals, or other official purposes is illegal and constitutes fraud.

## Technical Details

- Pure HTML/CSS/JavaScript - no server required
- Uses jsPDF library for PDF generation
- Works offline after initial load
- All processing happens in the browser

## Document Features

### Paystubs
- Multiple pay periods (weekly, bi-weekly, semi-monthly, monthly)
- Automatic tax calculations (federal, Social Security, Medicare, state)
- Generate multiple paystubs at once
- Defaults to most recent Friday to avoid weekend date errors

### Social Security Letters
- Auto-generated Medicare numbers
- Realistic benefit amounts
- Default address and DOB
- Multiple letters per generation

### Tax Returns
- Automatic tax bracket calculations (2024 rates)
- Auto-calculated withholding (~15% of wages)
- Filing status defaults to Single
- Multiple tax years per generation

## License

This tool is provided as-is for testing and educational purposes only.
