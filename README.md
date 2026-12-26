# MSEDCL Consumer Camera Capture

Mobile-friendly camera OCR page for reading MSEDCL bill consumer numbers and names. Open the GitHub Pages HTTPS URL in Google Chrome on Android, allow camera access, and hold the bill steady in view. Images are processed in the browser and are not uploaded or saved; captured records are stored in local browser storage on that device.

The page requires a secure HTTPS context for live camera access. OCR uses Tesseract.js and downloads its language data from jsDelivr on first use, so an internet connection is needed.
