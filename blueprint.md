
# Blueprint: BithSafe - Women's Safety App

## Overview

This document outlines the plan and progress for a women's safety application named BithSafe. The goal is to create a user-friendly and reliable app that provides peace of mind through features like live location tracking, emergency alerts, and secure contact management.

## Style and Design

*   **Theme:** Modern, clean, and intuitive. The UI is designed to be easy to navigate, especially in high-stress situations. The new logo is a central part of the design.
*   **Color Palette:** A calming and trustworthy color scheme is used, with shades of blue, purple, and pink. The dark mode is the default theme.
*   **Typography:** Clear and legible fonts (Poppins) are used, with a focus on readability.
*   **Iconography:** Icons are used to supplement text and provide quick visual cues for different features.

## Features

### Implemented

*   **UI/UX:**
    *   A home screen with the app logo.
    *   A card-based layout for easy access to features.
    *   A theme provider for light/dark mode toggling.
    *   Use of Google Fonts (Poppins) for a modern look.
    *   A cohesive and visually appealing design.
*   **Live Location Tracking:**
    *   Added `location` and `google_maps_flutter` packages.
    *   Created a basic `LocationScreen` to display the user's current location on a Google Map.
    *   Configured Android (`AndroidManifest.xml`) with necessary permissions and a placeholder for the Google Maps API key.
    *   Recreated the iOS project structure and configured `Info.plist` and `AppDelegate.swift` with necessary permissions and placeholders for the Google Maps API key.
    *   Implemented navigation from the `HomeScreen` to the `LocationScreen`.
*   **Emergency SOS:**
    *   Added the `telephony` package for sending SMS messages.
    *   Added a prominent SOS `FloatingActionButton` to the `HomeScreen`.
    *   Implemented functionality to request SMS and location permissions.
    *   When the SOS button is pressed, the app gets the user's current location and sends an SMS with a Google Maps link to a hardcoded phone number.
    *   Added `SEND_SMS` permission to `AndroidManifest.xml`.

### Planned

*   **Live Location Tracking:**
    *   Continuously update and display the user's live location on the map.
    *   Implement functionality to share the live location with trusted contacts.
*   **Trusted Contacts:**
    *   A screen to add and manage trusted contacts.
    *   Contact information will be stored securely.
*   **Data Encryption:**
    *   Contact data will be encrypted using AES-256.

## Current Task

*   **Implement the 'Emergency SOS' feature.**
    *   Add `telephony` package for SMS functionality.
    *   Add a prominent SOS button to the home screen.
    *   Implement logic to get the current location and send an SMS to a trusted contact (currently a placeholder).
    *   Handle Android permissions for sending SMS.
