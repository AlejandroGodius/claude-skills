---
name: pdf-documents
description: "Use when creating, reading, editing, or converting PDF documents. Also triggers for generating proposals, reports, invoices, or any professional document output."
---

# PDF Document Expert

## Overview

Create, read, edit, and convert PDF documents using Python tools. Supports creating professional proposals, reports, invoices, and any document that needs PDF output.

## Tools Available

| Tool | Use For |
|------|---------|
| `reportlab` | Creating PDFs from scratch (full control) |
| `pypdf` | Merging, splitting, extracting text from existing PDFs |
| `pdfplumber` | Extracting tables and structured data |
| `weasyprint` | HTML/CSS to PDF conversion (easiest for styled docs) |

## Method 1: HTML to PDF (Recommended for styled documents)

Best for proposals, reports, invoices - anything that needs good design.

```python
# Install: pip install weasyprint
from weasyprint import HTML

html_content = """
<!DOCTYPE html>
<html>
<head>
<style>
  @page { size: A4; margin: 2cm; }
  body { font-family: 'Helvetica Neue', Arial, sans-serif; color: #333; }
  .header { background: #1a1a2e; color: white; padding: 40px; margin: -2cm -2cm 2cm -2cm; }
  .header h1 { font-size: 32px; margin: 0; }
  .header .subtitle { color: #a0a0cc; font-size: 16px; }
  .section { margin-bottom: 24px; }
  .section h2 { color: #1a1a2e; border-bottom: 2px solid #e94560; padding-bottom: 8px; }
  .price-box { background: #f5f5f5; padding: 20px; border-radius: 8px; text-align: center; }
  .price { font-size: 48px; font-weight: bold; color: #e94560; }
  table { width: 100%; border-collapse: collapse; }
  th { background: #1a1a2e; color: white; padding: 12px; text-align: left; }
  td { padding: 12px; border-bottom: 1px solid #eee; }
  tr:nth-child(even) { background: #f9f9f9; }
</style>
</head>
<body>
  <div class="header">
    <h1>Proposal Title</h1>
    <p class="subtitle">Prepared for Client Name</p>
  </div>
  <!-- Content here -->
</body>
</html>
"""

HTML(string=html_content).write_pdf('proposal.pdf')
```

## Method 2: ReportLab (Full control)

Best for complex layouts, charts, watermarks.

```python
from reportlab.lib.pagesizes import A4
from reportlab.lib.units import cm, mm
from reportlab.lib.colors import HexColor
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, Table, TableStyle
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle

doc = SimpleDocTemplate("report.pdf", pagesize=A4,
    topMargin=2*cm, bottomMargin=2*cm, leftMargin=2.5*cm, rightMargin=2.5*cm)

styles = getSampleStyleSheet()
styles.add(ParagraphStyle(name='CustomTitle',
    fontSize=28, textColor=HexColor('#1a1a2e'),
    spaceAfter=20, fontName='Helvetica-Bold'))

elements = []
elements.append(Paragraph("Report Title", styles['CustomTitle']))
elements.append(Spacer(1, 12))

# Table
data = [['Item', 'Description', 'Price'],
        ['Service A', 'Description here', '$1,000'],
        ['Service B', 'Description here', '$2,000']]

table = Table(data, colWidths=[4*cm, 8*cm, 3*cm])
table.setStyle(TableStyle([
    ('BACKGROUND', (0, 0), (-1, 0), HexColor('#1a1a2e')),
    ('TEXTCOLOR', (0, 0), (-1, 0), HexColor('#ffffff')),
    ('FONTSIZE', (0, 0), (-1, -1), 11),
    ('BOTTOMPADDING', (0, 0), (-1, -1), 12),
    ('GRID', (0, 0), (-1, -1), 0.5, HexColor('#cccccc')),
    ('ROWBACKGROUNDS', (0, 1), (-1, -1), [HexColor('#ffffff'), HexColor('#f5f5f5')]),
]))
elements.append(table)

doc.build(elements)
```

## Reading & Extracting from PDFs

### Extract Text
```python
from pypdf import PdfReader

reader = PdfReader("document.pdf")
for page in reader.pages:
    text = page.extract_text()
    print(text)
```

### Extract Tables
```python
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    for page in pdf.pages:
        tables = page.extract_tables()
        for table in tables:
            for row in table:
                print(row)
```

### Merge PDFs
```python
from pypdf import PdfMerger

merger = PdfMerger()
merger.append("doc1.pdf")
merger.append("doc2.pdf")
merger.write("combined.pdf")
merger.close()
```

## Professional Document Templates

### Proposal Structure
1. Cover page (title, client, date, logo)
2. Executive summary (1 paragraph)
3. Problem / Opportunity
4. Proposed Solution
5. Scope of work (table)
6. Timeline (visual or table)
7. Pricing (table with totals)
8. Terms & conditions
9. Call to action

### Invoice Structure
1. Header (company info, logo)
2. Invoice number, date, due date
3. Bill to (client info)
4. Line items table (description, qty, rate, amount)
5. Subtotal, tax, total
6. Payment instructions
7. Footer (terms, contact)

## Tips

- **Use HTML/CSS method** for most documents - fastest and easiest to style
- **Use ReportLab** when you need pixel-perfect control or complex charts
- **Always embed fonts** to ensure consistent rendering
- **Test with real content** - lorem ipsum hides layout issues
- **A4 = 210mm x 297mm**, Letter = 8.5" x 11"
- **Keep margins** at least 2cm for print compatibility
