# ANNE Legal Clearance Desk

A demonstration dashboard that triages legal requests. It checks contracts, questionnaires and cases, shows when there is no need for legal approval, and drafts the referral email when there is.

**Every company, person, number, contract and case here is fictitious.** Laws, agencies and places are real. This is not legal advice.

## Put it on GitHub Pages

1. Create a repository and upload `index.html`, `README.md`, the `ocr` folder, the `samples` folder and the `extension` folder.
2. Open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
3. Open the link GitHub gives you.

There is nothing to install. `index.html` contains the site. The `ocr` folder reads scanned documents.

## Try it

On Home, type anything in the box: a legal question, "What is due this week?", "Who approves a USD 300,000 contract?", "Convert USD 1,500 to pesos", or paste an email or a contract. Follow up with "why?" or "who approves?". The answers come from the material built into the page. When there is none, ANNE says so and offers a web search or an email to Legal.

Add any file from `samples` on Home. These results assume the starting conversion rate of PHP 60 in Settings. If you change it, contracts in the samples may be flagged for their rate.

| File | Expected result |
|---|---|
| workspace-agreement-aligned (.pdf, .docx) | Cleared. No need for legal approval |
| workspace-agreement-clerical-errors (.pdf, .docx) | For correction, with a table of exact changes |
| workspace-agreement-client-edits (.pdf, .docx) | For legal approval |
| workspace-agreement-business-changes.docx | For SMT approval. No need for legal approval |
| eor-agreement-wrong-figures.docx | For correction |
| parking-agreement-wrong-entity.pdf | For correction |
| client-paper-master-services.pdf | For legal approval, with a full report |
| addendum-no-template (.pdf, .docx) | No template exists, so every provision is read and compared with the usual positions |
| accreditation-questionnaire.xlsx | Routine answers filled in, two for legal approval |
| small-claims-summons.pdf | Opens in Civil cases with the due date and referral email |
| prosecutor-subpoena.pdf | Opens in Criminal cases with the first steps and referral email |
| labor-complaint.pdf | Exposure computed and referral email drafted |

## How decisions are routed

- **Process owner:** correct names, figures and dates. No approval is needed.
- **SMT:** business risks, such as payment terms, price or a missing client document. ANNE prepares a one-page brief with the risk and the cost.
- **Legal:** changes to legal protections, such as liability, privacy or governing law.

The routes are starting settings. Change them under Settings to follow your designation of authority. SMT decisions and legal advice are saved in Knowledge and shown when a similar question is asked.

ANNE picks the approver from the business unit, the kind of request and the amount, and addresses the email to that person. The approvers in this public version are invented. To use your own list, open Records, Registry and import a CSV or Excel file. It stays in your browser. **Never commit a file with real names or email addresses.**

ANNE is not connected to ERP, OSP or Outlook. Export a file from them and import it under Knowledge.

## Privacy

- Files are read inside the browser and stored only there. The site has no server.
- Only Research, "Check the live web" and the live conversion rate use the internet. They send the words you search for, never your files.
- **Do not upload real contracts or case papers to the public demo.**
- Never commit an API key. A live search key is typed in Settings and kept in memory until the page closes.
- "View as" changes the demo view only. It is not a login or access control.

## Limits

- ANNE does not send email. It opens the message in Outlook or Gmail in the browser, in the default email app, or in the Share menu. Websites cannot attach files to Outlook or Gmail, so ANNE saves the report to Downloads for the user to attach. **Email file** saves an `.eml` with the attachments inside.
- **ANNE Mail extension** (Chrome and Edge, optional): attaches the files in Outlook on the web or Gmail. Get it in **Settings > Mail extension**. It works only on the address listed in its `manifest.json` and `background.js`, so change both if you host the site elsewhere. It keeps the files in memory until the message takes them, for up to ten minutes, and never presses Send.
- **Clients** shows one view of a client. The records in `src/clients.js` are invented, and the ERP and OSP connection is simulated. A live version needs a secure server that calls those systems for the signed-in user. Do not put keys or real records in this site.
- **Clear records** under Matters, Files or Settings deletes what the browser remembers.
- Scans and photos are read by text recognition. Always compare names, dates and amounts with the original. Scans are not read when `index.html` is opened from a folder.
- Answers in Ask are general and prepared in advance. They need review by a lawyer before use on a real matter.
- Conversion rates are placeholders.
- Exposure figures are planning estimates, not a view on the merits.

## Third-party software

PDF.js (Apache-2.0), JSZip (MIT), Tesseract.js and its English data (Apache-2.0), Barlow Condensed and Karla fonts (OFL-1.1).
