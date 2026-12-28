# QR Code Builder: spec

Last updated: 2026-12-28

## Purpose

A Windows app that makes QR codes which link straight to a website, with no adverts, accounts or tracking.

## Status

Working. Version 1.0, released on 16 October 2026 and unchanged since. Whether it is in regular use is unknown.

## What it does

- Shows the QR code as the web address is typed.
- Changes colours and shapes, and adds a logo.
- Saves PNG, SVG and EPS files in one click, for screen and print.
- Works offline.

## How it works

- One Python file, `main.py`, with a CustomTkinter window.
- Nothing is sent over the internet to make a code.

## Updating and releasing

Install with `install.bat`. There is no other release step: change the code, test it on Windows and merge to `master`.

## Known limits

- Windows only.
- Codes can't be changed after printing, and scans aren't counted.
- Low-contrast colours or a large logo can stop a code scanning, so test each one before printing.
- There are no automated tests.

## What's next

Not recorded in the repository.
