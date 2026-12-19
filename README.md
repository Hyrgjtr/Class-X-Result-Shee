# Class X Result Sheet (Excel)

An Excel-based result management system for a Class X mock test. Enter marks once, and the workbook automatically calculates totals, percentages, grades, ranks and remarks, generates a printable report card for any roll number, and shows a class dashboard.

> Built for the **আকরিক (ORE) HS/MP Mock Test 2026**, Class X, roll numbers 101 to 220.

## Features

- **Marks Entry**: one row per student (SL, Roll, Reg. No., Name) with 8 subject columns. Total, Percentage, Grade, Rank and Remark are filled in by formulas.
- **Absent support**: type `AB` for an absent student and the sheet still works.
- **Report Card**: pick a roll number from a dropdown and get a ready-to-print progress report.
- **Dashboard**: total students, results entered, class average, highest total, Top 10 merit list, subject-wise summary and charts.
- **Guide / Settings**: change full marks per subject and grade boundaries in one place; everything updates.
- **No Pass/Fail label** anywhere, by design. Only grades and remarks are shown.

## Subjects

Bangla, English, Math, Life Science, Physical Science, Chemistry, Geography, History.

Each subject is out of 90 marks. Physical Science (51) and Chemistry (39) are one paper marked separately, adding up to 90.

## Grading

| Percentage | Grade |
|-----------|-------|
| 90 and above | A+ |
| 80 to 89 | A |
| 70 to 79 | B+ |
| 60 to 69 | B |
| 50 to 59 | C |
| Below 50 | D |

Boundaries can be edited in the **Guide** sheet.

## Workbook structure

| Sheet | Purpose |
|-------|---------|
| `Guide` | Settings: full marks, grade bands, remarks, usage notes |
| `Marks Entry` | Enter marks here; results are calculated automatically |
| `Report Card` | Printable report card, chosen by roll number |
| `Dashboard` | Class statistics, merit list and charts |

## How to use

1. Download `Result_Sheet_Class_X.xlsx` and open it in Microsoft Excel (or LibreOffice Calc).
2. Check the **Guide** sheet and adjust full marks or grade bands if needed.
3. Type each student's marks in **Marks Entry** (columns E to L). Do not edit the formula columns M to R.
4. Open **Report Card**, choose a roll number from the dropdown, and print or save as PDF.
5. See **Dashboard** for the merit list and class summary.

## Tech

- Microsoft Excel (.xlsx)
- Formulas only (`IF`, `SUM`, `RANK`, `INDEX`/`MATCH`), no macros, so it is safe to open anywhere.

## Privacy note

The template can be shared with sample or blank student data. Do not publish real student names, registration numbers or marks in a public repository.

## Author

**Shopnil Dey**, Krishnanagar, West Bengal

## License

Free to use and modify for educational purposes.
