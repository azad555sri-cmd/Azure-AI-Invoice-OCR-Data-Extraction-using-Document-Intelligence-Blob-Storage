# Azure AI Invoice Data Extraction using Document Intelligence & Blob Storage

## Overview
This repository contains a production-ready **Azure AI pipeline** for automated invoice processing.  
It leverages **Azure Document Intelligence** to extract structured data from invoice images and integrates with **Azure Blob Storage** for secure and scalable storage.  
This solution enables intelligent document processing workflows for enterprises, reducing manual data entry and improving accuracy.

## Features
- Automated extraction of invoice fields (e.g., items, amounts, vendor info)
- Integration with **Azure Blob Storage** for storage and retrieval of invoice images
- Built using **Azure Form Recognizer / Document Intelligence**
- Scalable and cloud-native architecture
- Easy to extend for other document types

## Prerequisites
- Python 3.8+
- Azure Subscription with:
  - **Azure Form Recognizer** / **Document Intelligence**
  - **Azure Blob Storage**
- Install required Python packages:
```bash
pip install azure-storage-blob azure-identity azure-ai-formrecognizer Pillow
