# Currency Converter

## Description

A browser interface for converting an entered amount between selected currencies using a remote exchange-rate API.

## Features

- Amount input with fallback to 1 for non-positive or non-numeric values.
- Dropdowns populated from a currency-code list.
- Country flag images updated when a currency is selected.
- Exchange-rate lookup and converted amount display.

## Tech Stack

- HTML5 for form controls and page structure.
- CSS3 for responsive styling.
- Vanilla JavaScript for dropdowns, flag updates, API requests, and conversion.
- CurrencyAPI endpoint and FlagsAPI image service.
- No framework or build tool.

## Run and Verification

- Serve the folder with `python -m http.server` and open `index.html`.
- The published GitHub Pages page returned HTTP 200, but conversion could not be verified because the API URL assembled by the app is malformed. No request was made using the embedded credential.
- Critical security issue: a live-looking API credential is embedded in `script.js` locally and in the public GitHub file. Revoke/rotate it immediately and remove it from tracked history where possible; browser-side keys are visible to visitors.
- The currency-to-country mapping also needs review: it is not a reliable one-to-one mapping (for example, XOF is mapped to Belgium).

## Repository and README Review

- The configured public repository exists at [Khizarali07/Currency-Converter](https://github.com/Khizarali07/Currency-Converter); its visible files match the local project.
- The README is readable and has basic run instructions, but it inaccurately suggests a “public API (or mock)” and links to `info.txt` for API key notes while the credential is actually hard-coded in `script.js`. Document the real service and key handling after fixing the security issue.
- The GitHub About text calls the rates accurate and real-time, which should be qualified by the provider's update schedule and the working API integration.
- A local-vs-remote commit comparison was unavailable because Git is not installed or on PATH in this environment.
