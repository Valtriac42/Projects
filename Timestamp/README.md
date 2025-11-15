# Timestamp Screenshot Uploader

A Python script that automates capturing timestamped screenshots and uploading them directly to Google Drive. Designed to simplify screenshot management, improve productivity, and keep files organized without manual effort.

## Table of Contents

- [Overview](#overview)
  - [Purpose](#purpose)
  - [Features](#features)
- [My Process](#my-process)
  - [Built With](#built-with)
  - [Setup & Requirements](#setup--requirements)
- [Useful Resources](#useful-resources)
- [Author](#author)

---

## Overview

### Purpose

This script was created to automate the workflow of capturing screenshots with precise timestamps and securely uploading them to Google Drive using OAuth authentication.

### Features

- 📸 **Automatic Timestamped Screenshots**  
- ☁️ **Google Drive Upload Integration**  
- 🔐 **Secure OAuth 2.0 Authentication**  
- ⚠️ **Error Handling for Failed Uploads**  
- ⚡ **Improved Performance With Minimal Delay**

---

## My Process

### Built With

- Python  
- Google Drive API (OAuth 2.0)  
- PyAutoGUI  
- Google API Client Library  
- Native OS/time modules  

### Setup & Requirements

Install required packages:

```bash
pip install pyautogui google-auth google-auth-oauthlib google-auth-httplib2 google-api-python-client
