# Malicious File and URL Detection Application

A sophisticated security analysis tool that leverages Google Gemini 1.5 Flash AI to detect malicious files and URLs, providing real-time threat classification and security assessment.

## 🔍 Overview

This application provides comprehensive security analysis for files and URLs, utilizing advanced AI-powered detection to identify potential threats and classify URLs into distinct security categories.

## ✨ Features

- **File Analysis**: Upload and analyze files to detect potential malicious content
- **URL Classification**: Categorize URLs into four security levels:
  - **Benign** ✅ - Safe and trustworthy
  - **Phishing** ⚠️ - Fraudulent websites designed to steal sensitive information
  - **Malware** 🦠 - URLs that distribute viruses and malicious software
  - **Defacement** 🚫 - Compromised websites displaying unauthorized content
- **AI-Powered Detection**: Utilizes Google Gemini 1.5 Flash for accurate threat assessment
- **Real-time Results**: Instant analysis and classification

## 🏗️ Architecture

### Backend (`main.py`)
- Built with Flask framework
- Integrates Google Gemini 1.5 Flash Generative AI model
- Implements secure API key management using environment variables
- Processes file uploads and URL submissions
- Generates detailed security assessments

### Frontend (`templates/index.html`)
- Responsive HTML5 interface with Jinja2 templating
- Modern CSS styling for enhanced user experience
- JavaScript-powered interactive elements
- Clean and intuitive design

## 🎯 Performance

The application achieves **over 85% accuracy** in detecting malicious files and URLs, providing reliable security assessments for various threat types.

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Flask
- Google Gemini API key

### Installation

1. Clone the repository:
```bash
git clone https://github.com/richochetclementine1315/.Malicious-File-and-URL-detection-app.git
cd .Malicious-File-and-URL-detection-app
