# Website QA Checklist Before Client Handoff

A short, practical checklist for freelancers, agencies and small dev teams to run before a website or web app goes to a client or goes live. It focuses on the things that fail quietly: a contact form that says thanks but never delivers, a staging `noindex` left on in production, a canonical pointing at the wrong host, old URLs that stop redirecting.

Full walkthrough with the reasoning behind each check: [The website QA checklist I run before I send a site to a client](https://launchqa.io/blog/website-qa-checklist-before-client-handoff).

## Files

- [`checklist.md`](checklist.md): Markdown with GitHub task list checkboxes. Copy it into an issue, a PR description or your notes.
- [`checklist.csv`](checklist.csv): the same checks as a spreadsheet (Google Sheets, Excel, Notion import) with Done and Notes columns.

## The checklist

# Website QA: [project name] | URL: | Commit: | Date: | Browsers and devices:
 
## Environment
- [ ] Tested on the preview deploy, production settings checked
- [ ] Test accounts for each role
- [ ] Test data cleanup planned
 
## Core flows
- [ ] Contact form: email arrives, not in spam, reply-to correct
- [ ] Form errors handled: empty, invalid, failed
- [ ] Sign up, verification, login, logout, password reset
- [ ] Roles: users only see what they should
- [ ] Checkout: success, decline, receipt, live webhook secret
- [ ] Menus, footer, CTAs, tel and mailto links
- [ ] Site search and empty states
 
## Mobile and browsers
- [ ] Chrome, Safari, real iPhone, Chrome devtools mobile sizes
- [ ] No horizontal scroll, readable text, tappable buttons
- [ ] Keyboard types and mobile menu behavior
 
## Silent failures
- [ ] Webhooks and integrations received the real event
- [ ] Analytics in the production property, events fire once
- [ ] Old URLs redirect (301 or 308), http to https
- [ ] No leftover password, noindex or test banner
 
## SEO and sharing
- [ ] Unique title and description, one H1 per page
- [ ] Canonical, sitemap.xml, robots.txt
- [ ] Custom 404 returns a real 404
- [ ] Share preview and OG image look right, favicon set
 
## Content
- [ ] No lorem ipsum, TODO or test text
- [ ] Client details correct, footer year, legal pages linked
- [ ] Default CMS content and test data removed
 
## Go-live and speed (separate checklists): speed, accessibility, SSL and DNS checked
 
## Backups and handoff
- [ ] Backup taken and restore path known
- [ ] Account ownership list, credentials shared securely
- [ ] Handoff doc sent: logins, what was tested, known issues
 

## Free tools that help with specific checks

These are free, need no signup, and each checks one thing:

- [Contact form tester](https://launchqa.io/tools/contact-form-tester): paste your contact page URL to find setup problems that stop form messages arriving, like staging form URLs, missing fields or no submit button. It checks the setup, not whether the email lands in the inbox, so still send a real test message.
- [Noindex checker](https://launchqa.io/tools/noindex-checker): checks a URL for a noindex tag, an X-Robots-Tag header, a robots.txt block and a wrong canonical.
- [Canonical checker](https://launchqa.io/tools/canonical-checker): shows a page's canonical tag and whether it points at the right page instead of a staging or localhost address.
- Contact form delivery write-up: [Contact form not sending email? How to test it](https://launchqa.io/blog/contact-form-not-sending-email).

## Contributing

Suggestions for checks that catch real handoff problems are welcome as issues or pull requests.

## License

[Choose: MIT or CC BY 4.0]

---

Maintained by [Davon Wilson](https://github.com/davonwil3), who is building [LaunchQA](https://launchqa.io), an AI QA engineer for agencies and developers (early access waitlist open).
