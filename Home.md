# ThinLine Radio Wiki

ThinLine Radio is a self-hosted scanner server. It takes calls from SDRTrunk, Trunk Recorder and other recorders, stores them, and streams them live to the web app and the ThinLine Radio mobile apps. These pages cover installing the server and running it from the **Admin** page.

New here? Install the server for your platform, then read the [Admin Overview](3.0.0-Admin-Overview) for a tour of the admin page.

![The ThinLine Radio admin page](images/admin-users.png)

## 1. Installation

- [Windows](1.0.0-Windows-Installation)
  - [Install PostgreSQL on Windows](1.0.1-PostgresSQL-Windows-Install)
  - [Install ThinLine Radio on Windows](1.0.2-Thinline-Radio-Install-on-Windows-OS)
  - [Set up a Cloudflare Tunnel on Windows](1.0.3-How-to-Set-Up-a-Cloudflare-Tunnel-For-Windows)
- [Linux (Ubuntu)](1.1.0-Linux-Installation)
- [Docker](1.2.0-Docker-Install)
- [macOS](1.3.0-MAC-OS-Install)

## 2. First-time setup

- [Branding and logo](2.0.0-Configure-Server-Branding)
- [Email via SMTP](2.0.1-Configuring-Email-via-SMTP)
- [Stripe billing](2.1.0-Configuring-Stripe)
- [Main systems and subsystems](2.2.0-Main-Systems-and-Subsystems)
- [Radio Reference updates](2.3.0-Radio-Reference-Updates)

## 3. Admin guide

**Getting started**
- [Admin Overview](3.0.0-Admin-Overview): signing in, the layout, search and saving

**Radio setup**
- [Systems, Talkgroups and Units](3.1.0-Systems-Talkgroups-and-Units)
- [Groups and Tags](3.1.1-Groups-and-Tags)
- [API Keys and Uploading Calls](3.3.0-API-Keys-and-Uploading-Calls): SDRTrunk, Trunk Recorder and HTTP uploads
- [Dirwatch](3.3.1-Dirwatch): import audio files from a folder
- [Downstreams](3.3.2-Downstreams): forward calls to another server

**People and access**
- [Users](3.2.0-Users)
- [User Groups](3.2.1-User-Groups): access, delays, features and billing
- [User Registration and Invitations](3.2.2-User-Registration-and-Invitations)
- [Admin Roles](3.2.3-Admin-Roles): give someone part of the admin page
- [Share Links](3.5.1-Share-Links): let anyone listen to chosen channels

**Options and Settings**
- [Options and Settings](3.4.0-Options-and-Settings): every panel at a glance
- [Transcription](3.4.1-Transcription)
- [Alerts, Keywords and Tones](3.4.2-Alerts-Keywords-and-Tones)
- [Thinline Radio Services and Push Notifications](3.4.3-Thinline-Radio-Services-and-Push-Notifications)
- [Call Natures, Mapping and Transcript Parser](3.5.2-Call-Natures-Mapping-and-Transcript-Parser)

**Operations**
- [Logs and Listeners](3.5.0-Logs-and-Listeners)
- [System Health and Server Alerts](3.5.3-System-Health-and-Server-Alerts)
- [Dispatch Alerts](3.5.4-Dispatch-Alerts)
- [SDR Health](3.5.5-SDR-Health)
- [Tools](3.6.0-Tools): imports, admin password, config backup, purge
- [Assistant](3.7.0-Assistant)
- [Central Management](3.7.1-Central-Management)

## Getting help

- Releases and downloads: [GitHub Releases](https://github.com/Thinline-Dynamic-Solutions/ThinLineRadio/releases)
- Bugs and feature requests: [GitHub Issues](https://github.com/Thinline-Dynamic-Solutions/ThinLineRadio/issues)
