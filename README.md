# AOWL Active Tab Watermark Decoder Privacy Policy

Chrome Extension Name: AOWL Active Tab Watermark Decoder

Last updated: May 28, 2026

This Privacy Policy describes how AOWL Active Tab Watermark Decoder, a Chrome Extension provided by Audionyx/AOWL, handles information when you use the extension.

## Summary

AOWL Active Tab Watermark Decoder is designed to detect AOWL/CryptoWatermark metadata from audio playing in the active browser tab.

We do not require users to create an account or sign in to use the extension. We do not collect personally identifiable information such as name, email address, phone number, mailing address, government ID, payment information, or account credentials through the extension.

The extension may access audio from the active tab only after you click the extension icon. The raw active-tab audio is processed locally in your browser. The extension does not upload or stream raw tab audio to AOWL servers.

When the local decoder detects a potential watermark identifier, the extension sends only the information needed to verify and resolve that watermark with AOWL backend services.

AOWL uses information received from Chrome extension APIs only to provide or improve the extension's single purpose and user-facing features. AOWL does not use or transfer extension user data for personalized, retargeted, or interest-based advertising.

## Information We Do Not Collect

The extension does not collect:

- Names, email addresses, phone numbers, mailing addresses, or other direct personal identifiers.
- Account credentials or passwords.
- Payment information.
- Government identifiers.
- Chrome cookies.
- Browser history.
- Form inputs or keystrokes.
- Page text, selected text, screenshots, or full DOM content.
- User profile information from Chrome.
- Analytics identifiers for advertising or cross-site tracking.

The extension does not use cookies and does not read, modify, or transmit Chrome cookie data.

## Information the Extension Accesses

To perform its single purpose, the extension may access:

- Active tab audio, only after you click the extension icon and while the extension is actively decoding.
- Active tab URL, title, tab ID, and favicon URL, used to show where a watermark was detected and to let you return to the source tab.
- Locally decoded watermark-related data, if a watermark signal is detected.
- Public media and ownership metadata returned by AOWL backend services for a detected watermark.

The extension does not continuously monitor all browsing activity. It operates on the active tab selected by the user action.

## Audio Processing

The extension captures audio from the active tab to detect embedded watermark metadata. Raw audio samples are processed locally inside the browser using the packaged decoder and WebAssembly module.

Raw active-tab audio is not uploaded, streamed, stored, or transmitted to AOWL servers.

If no watermark is detected, no watermark lookup is sent for that audio.

## Information Sent to AOWL Backend Services

When the local decoder detects encrypted watermark data, the extension may contact AOWL backend services to verify and resolve the detected watermark. These requests may include:

- A crypto handshake request used to initialize the decoder connection.
- A decoder-generated token for the handshake.
- Encrypted watermark message data produced by the local decoder.
- A connection ID used by the backend to process the encrypted watermark message.
- An audio-derived decoder result or encrypted sample fragment required to verify the detected watermark, if applicable.
- A detected watermark key ID for lookup.
- A media ID for public media metadata lookup.

These backend requests are used only to decrypt, verify, and resolve watermark metadata. They are not used to identify the user or build a user profile.

Like most web services, AOWL backend services may receive standard server log information when requests are made, such as IP address, user agent, request timestamp, request URL, response status, and error logs. These logs are used to operate, secure, debug, and improve the service.

The extension may also associate the detected result with the active tab URL and title locally in the extension UI so the user can see where the detection occurred.

## Local Storage

The extension uses Chrome local storage to keep extension state on the user's device, including:

- Current capture status.
- Recent detected watermark metadata.
- Active or selected tab context shown in the extension UI.
- Unread detection count.
- Optional developer configuration values, if manually set.

This data is stored locally in the user's browser. It is not used for advertising or cross-site tracking.

## Third-Party Sharing

The extension sends watermark verification and lookup requests to AOWL backend services. We do not sell personal information. We do not share extension data with advertisers or data brokers.

Public media metadata returned by the backend may include public ownership or media information associated with the detected watermark, such as public profile or media links.

## Login and Accounts

Using this Chrome Extension does not require login, account creation, or authentication.

## Cookies and Similar Technologies

The extension does not use cookies. It does not read, write, collect, transmit, or modify Chrome cookies.

The extension does not access browser history, bookmarks, downloads, or saved passwords.

## Remote Code

The extension's executable code is packaged with the extension. The extension does not download or execute remote JavaScript code.

The extension may contact AOWL backend services for data processing and watermark lookup. Remote responses are treated as data, not executable extension code.

## Data Retention

The extension keeps recent detection state locally in Chrome storage so the popup can display recent results. Users can remove this local data by uninstalling the extension or clearing extension site data through Chrome.

Backend retention for watermark verification requests is limited to what is necessary to operate, secure, debug, and improve the AOWL watermark verification service. AOWL does not use these requests to create personal user profiles.

## Security

The extension uses HTTPS for production backend communication. The extension does not include hardcoded user credentials, private keys, or user secrets.

## Changes to This Policy

We may update this Privacy Policy from time to time. If we make material changes, we will update the "Last updated" date above.

## Contact

For privacy questions about AOWL Active Tab Watermark Decoder, contact:

- info@audionyx.ai
- audionyx.ai@gmail.com
