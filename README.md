# 💰 Business Logic Error (Negative Quantity) in OWASP Juice Shop

This repository contains a Proof of Concept (PoC) for a Business Logic Error vulnerability found in OWASP Juice Shop, allowing manipulation of order totals via negative quantities.

## 🎯 Vulnerability Details

*   **Target Application:** OWASP Juice Shop
*   **Vulnerable Endpoint:** `POST /api/BasketItems/`
*   **Vulnerability Type:** Business Logic / Insecure Design
*   **Severity:** 🔴 High
*   **CWE:** [CWE-840](https://cwe.mitre.org/data/definitions/840.html)
*   **OWASP Top 10:** A06:2025 – Insecure Design / Business Logic

## 📝 Description

The application fails to validate that the `quantity` parameter in the shopping basket is a positive integer. By intercepting the update request and setting `quantity` to a negative value (e.g., `-5`), the server accepts the data and recalculates the total order price to a negative amount.
