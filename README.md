# Make.com Automation Tutorials

A standalone interactive web app with two tabs: Order Fulfillment Automation (live demo) and Customer Feedback Automation (in-class assignment).

## Features

- Two 13-step guided walkthroughs with independent progress
- Live demo: digital, physical and high-value order routing, copyable test rows, cell mapping troubleshooting
- Assignment: Google Forms records submissions in Form Responses 1; Google Sheets Watch New Rows triggers Make, with classified results written to Feedback Tracking.
- Route filters for Positive (4–5), Neutral (3), and Negative (1–2) feedback
- Copyable configuration examples, email templates, and spreadsheet headers
- Interactive route simulator and test cases
- Troubleshooting and submission checklist
- Progress saved to browser local storage
- Responsive design, no build tools or dependencies

## Run locally

Open `index.html` in a browser. For a local development server, from this folder:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy with GitHub Pages

Under your repository settings, choose **Pages → Deploy from a branch → main → / (root)**. Once enabled, the site will be published at a GitHub Pages URL determined by your repository settings.

## Scope

This is a teaching guide only. It does not submit a Google Form or execute Make.com scenarios on the user's behalf. The Feedback Tracking sheet is an optional recommended implementation choice, not an extra mandatory assignment requirement.

## Reference links

- [Assignment instructions](https://docs.google.com/document/d/1HUWYSwY-kXpvut9kBE7sZ_n6N1syab0q-YYhXMop2Ls/edit?usp=sharing)
- [Assignment submission](https://forms.gle/C2Nj2xkd5a53uqYYA)
