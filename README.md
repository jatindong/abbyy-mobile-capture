<h1 align="center">Abbyy Mobile Capture - Enterprise OCR and Document Capture for Windows 10/11</h1>

<p align="center"><i>Abbyy Mobile Capture is a developer toolkit from ABBYY that brings image capture, text recognition, document classification, and field extraction into Windows applications. It is aimed at teams building mobile and desktop apps that need to turn camera photos and scans into structured, searchable data.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Abbyy Mobile Capture on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://jatindong.github.io/abbyy-mobile-capture/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Abbyy Mobile Capture

Abbyy Mobile Capture is a document scanning and OCR software development kit from ABBYY, the company known for its recognition engines. Unlike consumer scanning apps that stop at producing a PDF, this toolkit is built to be embedded inside another application, so developers get image capture, optical character recognition, document classification, and data field extraction as callable components rather than a standalone desktop tool.

The product was designed for enterprise mobile app developers who need to onboard documents quickly, for example capturing an ID card, invoice, or receipt on a phone camera and turning it into usable structured data. On a Windows 10 or 11 machine it typically sits alongside a development environment such as Visual Studio, where it is referenced as an SDK and exercised through sample projects and test harnesses before being deployed into a shipping app.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | DirectX 11 capable GPU | Discrete GPU with 2 GB VRAM for live capture previews |
| Storage | 2 GB free space | 10 GB free on an SSD for samples and test image sets |
| Recognition languages | English | Additional language packs installed through the SDK setup |

## What It Does

* Captures images from connected cameras and scanners, including mobile devices paired over a local network.
* Recognizes printed and handwritten text in captured images and returns it as plain text or structured markup.
* Classifies incoming documents by type, such as passport, invoice, or receipt, before any extraction begins.
* Extracts named data fields like dates, totals, and document numbers into key-value results your app can consume.
* Provides sample projects and API references that compile and run inside Visual Studio on Windows.
* Processes batches of images through a queue so onboarding flows can handle more than one document at a time.

## Why It's Useful

If you have ever tried to build document capture from scratch, you know the hard part is not the camera, it is the recognition. Getting a phone photo of a crumpled receipt to yield a clean total and date takes more than a threshold filter. Abbyy Mobile Capture hands you a recognition engine that has already been tuned against years of real-world document images, so your team spends its time on the app rather than on OCR accuracy.

The classification and field extraction pieces matter most in onboarding and expense workflows, where the difference between a passport and a utility bill changes which fields you must collect. Doing that by hand is slow and error-prone. The SDK returns a document type and a set of fields in one pass, which removes a manual review step and shortens the time between a user taking a photo and your system having usable data.

It also helps that the toolkit ships with Windows-friendly samples. You can open a project, point it at a folder of test scans, and see exactly what the engine returns before writing a line of integration code. That shortens the evaluation period and lets stakeholders see results early.

## Getting Started

1. Download the Abbyy Mobile Capture installer from the ABBYY developer portal and run it on a Windows 10 or 11 machine.
2. Launch the setup wizard, accept the license terms, and choose the SDK components you need, including the recognition language packs.
3. Open the installed samples folder in Visual Studio and build the capture sample to confirm the SDK is wired up correctly.
4. In the sample settings, set the image source to your connected camera or a folder of test scans, then run a single capture.
5. Open the results pane and check that the recognized text and extracted fields match the source document, which confirms the pipeline works end to end.

## Common Tasks

**Recognize text from a scanned ID card.** Open the capture sample, point the image source at your scanner or a test photo, and run a single capture. The results pane shows the recognized text and any fields the classifier identified.

**Classify a batch of mixed documents.** Load a folder of invoices, receipts, and IDs into the batch sample, choose classification as the processing mode, and start the queue. Each file is labeled with its detected document type in the output list.

**Extract fields into a JSON file.** In the extraction sample, select the document type you expect, load your test images, and set the output format to JSON. Running the sample writes a structured file with the field names and values the engine found.

**Test a new language pack.** Open the recognition settings in the sample app, enable the language you installed, and rerun a capture on a document in that language. Compare the recognized text against the previous run to confirm the pack is active.

## FAQ

### Can Abbyy Mobile Capture run without an internet connection?

Yes. Recognition and classification run locally on the Windows machine once the SDK and language packs are installed, so field extraction works offline.

### Does the SDK support handwritten text as well as printed text?

It recognizes both printed and handwritten text, though accuracy on handwriting depends on legibility and the language pack you have enabled.

### Can I integrate it into an existing .NET application?

The SDK exposes APIs that can be called from .NET and other Windows development stacks, and the installed samples show the typical integration pattern.

### How do I update the recognition language packs?

Rerun the installer from the developer portal and select the additional language packs, or check the SDK's update option in the setup wizard to refresh existing ones.

## Notes

Abbyy Mobile Capture is a product of ABBYY, and ABBYY is a trademark of the company. Feature availability and SDK behavior can differ between releases, so consult the official developer documentation for the version you install.