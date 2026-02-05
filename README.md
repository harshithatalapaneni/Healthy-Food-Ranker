# Healthy Food Ranker 

**An end-to-end system to evaluate and rank the healthiness of food products using web scraping, OCR, and nutritional analysis.**

---

## Overview

The **Healthy Food Ranker** is an AI-powered solution that extracts product information from multiple sources — including online stores and user-uploaded images — and analyzes ingredients, allergens, and nutritional content to generate a **healthiness score** for food products. The system enables users to make informed dietary decisions based on objective health metrics.

Key features:

* Extract product details, ingredients, allergens, and nutrition info from **web pages** (e.g., Woolworths) or **images** of labels.
* Preprocess and clean OCR-extracted text for reliable data extraction.
* Compute structured nutrition tables from raw images using **computer vision and EasyOCR**.
* Rank products using a **health scoring algorithm** based on nutrition, ingredients, and allergens.
* Generate **comprehensive reports** with actionable insights.

---

## Features

* **Web Scraping & Data Extraction**:
  Extracts product name, details, ingredients, allergens, and nutrition from e-commerce websites.

* **OCR for Image-based Inputs**:
  Supports images of nutrition labels or ingredient lists, including preprocessing, denoising, and table detection.

* **Nutrition Table Parsing**:
  Converts OCR-detected tables into structured JSON with per-serving and per-100g values.

* **Ingredients & Allergen Analysis**:
  Parses text to extract individual ingredients and allergens for risk assessment.

* **Product Health Ranking**:
  Computes a health score based on calories, sugar, fat, fiber, protein, and allergens.

* **Reporting**:
  Generates detailed reports for multiple products including nutrition breakdown and health ranking.

---

## Tech Stack

* **Programming Languages:** Python
* **Web Scraping & HTTP Requests:** `requests`, `BeautifulSoup`
* **Data Processing & Analysis:** `pandas`, `numpy`, `re`
* **Computer Vision & OCR:** `OpenCV`, `EasyOCR`
* **File Formats:** JSON, Excel (`openpyxl`)
* **Other Utilities:** Randomized delays for scraping, robust error handling

## Project Highlights

* Handles **both online and image-based data sources** for robust extraction.
* Implements **advanced OCR preprocessing** (CLAHE, denoising, sharpening, blurring) for improved accuracy.
* Converts unstructured OCR text into **structured nutrition tables**.
* Generates **healthiness scores** enabling easy comparison between products.
* Designed with **modularity and extensibility**, making it adaptable for new food datasets or health criteria.

