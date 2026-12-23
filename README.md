# Recover: Chargeback Evidence Desk

A desk for preparing chargeback evidence for e-commerce merchants, one client at a time, plus tools to find and reach stores that could use the service.

> **Source code is private.** This page describes what the project does and how it's built.

Give Recover a client's dispute export, support emails and delivery records. It matches them by order number, shows what each case still needs, and drafts a response to finish and save as a PDF. It runs entirely on the user's computer and never submits anything to a payment processor.

## What it does

### Evidence desk (local web app)
- **Separate client folders** so each merchant's data stays apart
- **Imports** disputes from Stripe, Shopify, PayPal and Square, plus orders, deliveries and support emails (.mbox, .eml, .csv), with manual column mapping when a header isn't recognized
- **Order matching** that links records to disputes automatically when order numbers agree, and suggests matches by customer email or tracking number for the user to confirm
- **Case queue** sorted by deadline, with what evidence each dispute type still needs (based on processor guidance)
- **Response drafts** exported to PDF and CSV, stamped DRAFT until every missing item is filled in

### Results, fees and invoices
- Tracks cases submitted, won and lost, amount recovered and a 20% contingency fee per client
- Bills only cases the service actually submitted
- Groups new wins into numbered invoices and tracks sent and paid status
- One-page monthly PDF report for each client

### Lead finder
- Scores US online stores from a StoreLeads, BuiltWith or Apollo export using public signals (platform, ad tags, reviews, prices, product count)
- Visits politely: follows robots.txt, waits 3+ seconds between requests and stops when a site refuses
- Collects only shared inboxes (like support@) from contact pages, and skips stores that ask not to be contacted
- Keeps a permanent do-not-contact list

### Outreach drafter
- Writes a three-email sequence (first note, 3-day and 7-day follow-ups) for review
- **Never sends email.** Drafts are imported into a dedicated sending tool on a separate domain
- Built for CAN-SPAM compliance: honest subjects, ad disclosure, postal address and opt-out line in every draft

## Privacy and safety

- The evidence desk makes no internet requests and refuses requests from other websites
- Client data lives outside the project folder, one folder per client
- Includes a weekly runbook, a service agreement template and a sending-domain checklist

## Built with

Python · local web server and HTML pages · SQLite · ReportLab (PDFs) · polite web scraping · unit and smoke tests

## Credit

Built on the open-source [Chargeback Evidence Desk](https://github.com/ZhenyuanPAN822/chargeback-evidence-desk) by ZhenyuanPAN822 (MIT License). Recover adds client folders, email, delivery and order imports, order matching, response PDFs, results and invoice tracking, monthly reports, the lead finder and the outreach drafter, and fixes to how evidence and deadlines are read.

*The evidence score shows how much proof is on file, not who will win. This project is not legal advice.*

---

Built by Philip Nedeltchev
