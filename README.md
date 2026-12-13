# Task 2 – Analyze a Phishing Email Sample

## Objective
Identify phishing characteristics in a suspicious email sample by reviewing
the sender, email body, header fields, URL and social-engineering techniques.

## Project contents
- `Sample-Email/phishing-email-sample.txt` – simulated phishing email.
- `Header-Analysis/sample-email-header.txt` – fabricated header for manual
  learning; not extracted from a real message.
- `Header-Analysis/url-analysis.txt` – safe URL observations.
- `Report/Phishing-Email-Analysis-Report.txt` – full analysis report.
- `Report/Phishing-Email-Analysis-Report.pdf` – formatted report.
- `Report/Phishing-Email-Analysis-Report.docx` – editable report.
- `Screenshots/` – screenshot evidence, where available.

## Important evidence note
The email and header are simulated. The `.example` domain is reserved for
documentation and is not a live phishing site. SPF, DKIM and DMARC failures
are illustrative values in the fabricated header, not verified results.

Google Admin Toolbox Messageheader was tested, but it did not recognize the
fabricated header as valid raw email header input. Therefore, the project
records this limitation and does not claim successful automated header
analysis.

## Tools
- Text editor (Notepad)
- Google Admin Toolbox Messageheader (attempted; parsing unsuccessful)
- Microsoft Word or compatible editor (optional, for DOCX)

## Conclusion
The simulated message demonstrates common phishing indicators: generic sender
domain, urgency, threat of account suspension, request for credentials and a
suspicious-looking login URL. The exercise also demonstrates the importance
of distinguishing simulated data from verified email evidence.

## Safety
Do not click suspicious links or provide credentials. Verify financial alerts
through the institution's official app or trusted contact details.
