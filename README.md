# Business workflow lab

Change the sample values in any tab to recalculate the result locally. No installation, login or real customer data required.

[Open the interactive lab](https://alokvishwa47.github.io/AMV-Workflow-Lab/) · [AMV Company](https://amvcomp.com/)

### AI and automation you can try

| Live demo | Try this | What happens |
| --- | --- | --- |
| [AI request routing](https://alokvishwa47.github.io/AMV-Workflow-Lab/#ai) | Enter “refund payment” and then “quote refund” | A local classifier flags billing and mixed requests for human review. |
| [Knowledge search](https://alokvishwa47.github.io/AMV-Workflow-Lab/#search) | Search for “supplier quote” | The matching policy excerpt includes its source. |
| [Workload forecast](https://alokvishwa47.github.io/AMV-Workflow-Lab/#forecast) | Enter 80, 90, 100, 110, 120 | The trend suggests 130 requests next month. |

These examples run in your browser with fictional data. They send no messages and make no external AI calls.

## How the examples work

The routing demo uses multinomial naive Bayes over a small English vocabulary. Rules flag unfamiliar, mixed and sensitive requests for review. This is a teaching example with no measured production accuracy. Knowledge search ranks three sample policies by keyword overlap and abstains on ties. The forecast fits a least-squares line to evenly spaced monthly counts. It excludes seasonality and clips negative predictions to zero.

## Explore the source

- [Multi-store inventory](https://github.com/AlokVishwa47/Retail-Inventory)
- [Payment reconciliation](https://github.com/AlokVishwa47/Payment-Reconciliation)
- [Invoice OCR and review](https://github.com/AlokVishwa47/Invoice-OCR)
- [Shift attendance](https://github.com/AlokVishwa47/Shift-Attendance)
- [Customer support assistant](https://github.com/AlokVishwa47/Support-Assistant)

Open `index.html` locally for an offline copy. The invoice tab accepts already extracted text. Payments are simulated.