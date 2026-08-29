# Awesome-Identity-Verification

## Top Identity Verification Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on KYC, Document Verification, Biometric Face Matching, Liveness Detection, AML Screening & Fraud Prevention*

**Last updated: August 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Identity Verification (IDV)**. These tools verify government-issued documents, match selfies to ID photos, detect liveness/spoofing, and support KYC/AML compliance for onboarding and ongoing risk management.



**Examples** include Persona, Onfido (Entrust), Jumio, Trulioo, Veriff, Socure, Sumsub, Shufti Pro, IDnow, Acuant, AU10TIX, and ComplyCube (the category leaders).



**Open-source emphasis**: Full commercial-grade identity verification platforms (with global document coverage, certified liveness, and regulatory audit trails) remain almost exclusively proprietary. However, useful open-source building blocks exist for OCR, face matching, liveness experiments, and self-hosted KYC prototypes. This section highlights every significant active project.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms



- **[Persona](https://withpersona.com/)**  

  Highly configurable, developer-friendly identity verification platform offering modular workflows for document checks, biometrics, and risk decisioning.



- **[Onfido (Entrust)](https://onfido.com/)**  

  Enterprise document and biometric verification solution with broad global coverage, now part of the Entrust identity portfolio.



- **[Jumio](https://www.jumio.com/)**  

  Established identity verification platform combining AI document recognition, biometric face matching, and ongoing KYC/AML capabilities for regulated industries.



- **[Trulioo](https://www.trulioo.com/)**  

  Global identity and business verification platform with extensive data-source coverage for individuals and entities across many countries.



- **[Veriff](https://www.veriff.com/)**  

  Fast, automation-focused identity verification service known for high pass rates, liveness detection, and global document support.



- **[Socure](https://www.socure.com/)**  

  AI-driven identity decisioning and fraud platform especially strong in U.S. financial services and high-volume risk scoring.



- **[Sumsub](https://sumsub.com/)**  

  All-in-one KYC/AML and identity verification platform popular with fintech, crypto, and global consumer applications.



- **[Shufti Pro](https://shuftipro.com/)**  

  Identity verification and KYC/AML solution offering document, facial, and address verification with broad geographic coverage.



- **[IDnow](https://www.idnow.io/)**  

  European identity verification provider supporting automated and video-based identification methods for regulated use cases.



- **[Acuant, AU10TIX, ComplyCube](https://www.acuant.com/)**  

  Additional specialized identity verification and document authentication platforms serving enterprise and compliance-focused customers.



## Open-Source GitHub Projects



- **[OpenBiometrics](https://github.com/openbm/openbiometrics)**  

  Open-source biometric platform providing face recognition, passive/active liveness, document processing (including MRZ), and identity verification APIs designed for developer-friendly integration.



- **[idmatch](https://github.com/maddevsio/idmatch)**  

  Open-source project for matching faces on ID cards with OCR capabilities, useful as a building block for document + selfie verification pipelines.



- **[KYC Beacon](https://github.com/bp-ventures/kyc-beacon)**  

  Early-stage open-source, self-hostable KYC / identity verification scaffold aiming to provide a transparent alternative to commercial IDV vendors.



- **[Video KYC & face-match prototypes](https://github.com/khatter05/videokyc)**  

  Projects that combine OCR, face detection, liveness checks, and real-time verification of a live face against an identity document.



- **[KYC/KYB automation examples](https://github.com/mocharil/KYC-KYB-Automation)**  

  FastAPI-based examples that perform ID card OCR, face comparison, and business document analysis for KYC and KYB workflows.



- **[Identity verification MVPs & PoCs](https://github.com/search?q=identity+verification+OR+KYC+OCR+face+match)**  

  Collection of proof-of-concept repositories demonstrating selfie-to-document matching, OCR extraction, and basic verification pipelines.



### Additional Strong Open-Source Options



- **OCR engines**: Tesseract, EasyOCR, PaddleOCR, and document-layout models used to extract data from ID cards and passports.

- **Face recognition & matching**: OpenCV, InsightFace, FaceNet-style embeddings, and related libraries for 1:1 verification.

- **Liveness / anti-spoofing research**: Academic and open models for passive and active liveness detection (use with caution in production).

- **MRZ parsers**: Libraries that read Machine Readable Zones on passports and ID cards according to ICAO standards.

- **Workflow orchestration**: Tools for building multi-step verification flows with human review queues.

- Privacy-preserving and on-device processing experiments aimed at reducing central storage of biometric data.



**Frameworks for building custom systems**:  

Combine open OCR + face-matching + (experimental) liveness models into a custom pipeline.  

Use a self-hosted backend for case management, audit logging, and decisioning.  

For anything beyond prototypes or low-risk internal use, most organizations still rely on commercial IDV providers because of global document coverage, certified liveness, fraud intelligence, and regulatory auditability.  

Open-source components are valuable for research, internal tools, and augmenting commercial solutions.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Identity verification involves highly sensitive personal data (biometrics, government IDs) and is subject to strict privacy, data-protection, and financial-crime regulations. Any system used for KYC/AML must comply with applicable laws and be validated for the intended risk level.

- Open-source prototypes are **not** substitutes for production-grade, certified identity verification services in regulated environments. Biometric accuracy, spoof detection, and document authenticity checks require rigorous testing and ongoing monitoring.



---



**Made for compliance officers, fintech builders, identity architects, and privacy-conscious teams.**  

Let's advance more transparent and controllable approaches to identity verification while respecting the high stakes of the domain.
