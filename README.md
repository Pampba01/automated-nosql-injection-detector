# Automated NoSQL Injection Detection for API Security

## 👤 Author

Pamphyls Batila

---

## 📌 Overview

This project builds on a manual NoSQL injection lab by introducing **automation for detecting injection vulnerabilities in APIs**.

The goal is to simulate how security engineers and researchers:

* Test APIs at scale
* Identify abnormal responses
* Detect potential injection vulnerabilities

---

## 🎯 Objectives

* Automate NoSQL injection testing using Python
* Identify abnormal API behavior based on responses
* Simulate attacker techniques in a controlled environment
* Lay groundwork for future AI-driven security monitoring

---

## 🛠️ Tools & Technologies

* Python (requests, JSON handling)
* Burp Suite (manual validation)
* NoSQL payload injection techniques
* API testing environments

---

## 🧪 Methodology

1. Define common NoSQL injection payloads:

   * `$gt`, `$nin`, `$ne`, `$regex`

2. Send payloads to API endpoint

3. Capture:

   * HTTP status codes
   * Response lengths
   * Response content

4. Identify anomalies:

   * Unexpected **200 responses**
   * Changes in response size
   * Error messages revealing internal logic

---

## 📊 Example Output

```json
{
  "payload": {"coupon": {"$gt": ""}},
  "status_code": 200,
  "response_length": 412
}
```

---

## 🔍 Key Findings

* Certain payloads resulted in **successful API responses (200)**
* Response variations indicated **bypass of validation logic**
* Injection success depended on payload structure and placement

---

## 🧠 Security Insight

Traditional security testing is manual and time-consuming.
This project demonstrates how automation can:

* Scale vulnerability detection
* Identify patterns in API behavior
* Support real-time monitoring systems

---

## 🤖 Future Work (AI Security Direction)

* Train a model to classify responses as:

  * Safe
  * Suspicious
  * Vulnerable

* Build a **behavioral monitoring system** for APIs

* Detect anomalies using statistical or ML-based approaches

---

## 🛡️ Mitigations

* Enforce strict input validation
* Use parameterized queries
* Implement schema validation
* Monitor API behavior for anomalies

---

## 📚 Skills Demonstrated

* API Security Testing
* NoSQL Injection
* Python Automation
* Threat Detection & Analysis
* Security Research Thinking

---

## ⚖️ Disclaimer

For educational purposes only. Testing was conducted in a controlled lab environment.
