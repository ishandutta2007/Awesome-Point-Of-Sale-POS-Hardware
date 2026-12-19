# Awesome-Point-Of-Sale-POS-Hardware

# Awesome-Point-Of-Sale-POS-Hardware

# Top Point of Sale (POS) Hardware & Terminal Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on POS Terminals, Payment Readers, Receipt Printers & Retail Hardware Integration*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / proprietary hardware ecosystems** and **open-source projects** for **Point of Sale (POS) Hardware**. These tools power physical checkout counters, EMV/NFC card readers, mobile tap-to-pay terminals, barcode scanners, cash drawers, and thermal ESC/POS receipt printers.

**Examples** include Stripe Reader, Square Reader, Toast, Clover, Shopify POS, Lightspeed, SumUp, Zettle by PayPal, Adyen POS, and Verifone (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted POS terminals, Raspberry Pi / Linux registers, EMV/NFC card reading kernels, serial payment terminal bridges, and ESC/POS printer drivers — ideal for merchants, hardware hackers, and fintech developers building open checkout infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Reader (Stripe Terminal)](https://stripe.com)**  
  Programmable POS hardware and pre-certified smart readers (S700, WisePOS E) for unified online and in-person payments.

- **[Square Reader & Register](https://squareup.com)**  
  All-in-one countertop registers, handheld terminals, and magstripe/chip/NFC card readers with integrated cloud POS.

- **[Toast](https://toasttab.com)**  
  Restaurant-grade touchscreen terminals, kitchen display systems (KDS), and handheld ordering/payment devices.

- **[Clover](https://clover.com)**  
  Modular countertop stations, mini terminals, and portable Flex handheld POS hardware with built-in receipt printers.

- **[Shopify POS](https://shopify.com)**  
  Retail countertop kits, mobile tap-and-chip readers, barcode scanners, and cash drawers synced with Shopify e-commerce.

- **[Lightspeed](https://lightspeedhq.com)**  
  Cloud-connected retail and hospitality hardware bundles including iPad stands, receipt printers, and integrated payment terminals.

- **[SumUp](https://sumup.com)**  
  Portable standalone touchscreen terminals (SumUp Solo) and Bluetooth mobile card readers for small merchants.

- **[Zettle by PayPal](https://zettle.com)**  
  Compact contactless card readers, docks, and mobile POS hardware kits with instant PayPal payout integration.

- **[Adyen POS](https://adyen.com)**  
  Enterprise-grade Android, countertop, and unattended payment terminals supporting global EMV and mobile wallets.

- **[Verifone](https://verifone.com)**  
  Industry-standard countertop PIN pads, portable wireless payment devices, and unattended self-service kiosks.


## Open-Source GitHub Projects

- **[Open Source Point of Sale (OSPOS)](https://github.com/opensourcepos/opensourcepos)**  
  Popular web-based POS register written in PHP/CodeIgniter supporting barcode scanners, receipt printing, and cash drawers.

- **[Posnic](https://github.com/Posnic/POS)**  
  Offline-first open-source POS and billing system for Linux, Windows, and macOS with support for thermal printers, scales, and dual displays.

- **[IotPOS](https://github.com/hiramvillarreal/iotpos)**  
  Embedded Linux POS software engineered for Raspberry Pi and single-board computers with direct GPIO serial thermal printer support.

- **[TailPOS](https://github.com/bailabs/tailpos)**  
  Offline-first mobile and tablet POS terminal built with React Native that syncs with ERPNext and prints via ESC/POS.

- **[FloCafe](https://github.com)**  
  Self-hosted, offline-capable restaurant and cafe POS with kitchen display systems (KDS) and thermal receipt printer support.

- **[Odoo Point of Sale](https://github.com)**  
  Full-featured open-source POS module with IoT Box hardware integration for payment terminals, scales, and receipt printers.

- **[EMV-NFC-Paycard-Enrollment](https://github.com/devnied/EMV-NFC-Paycard-Enrollment)**  
  Widely used Java library for reading and extracting EMV data from contactless NFC credit and debit cards on Android and PC/SC.

- **[DCEMV](https://github.com/vicente-da-silva/dcemv)**  
  Open-source EMV contact and contactless kernel stack with terminal payment application controls and smartcard reader drivers.

- **[openemv / emv-utils](https://github.com)**  
  Low-level C libraries and CLI utilities for ISO 7816, BER-TLV, ISO 8583, and EMV chip card terminal development.

- **[emvpt](https://github.com)**  
  Minimum Viable Payment Terminal simulator written in Rust for testing contact and contactless EMV chip transactions.

- **[zvt2sumup](https://github.com)**  
  Open-source payment gateway bridge connecting ZVT 13.13 POS cash registers to SumUp Solo and Reader terminal APIs.

- **[odoo_nexi_pos](https://github.com)**  
  Open-source integration connecting Nexi physical payment terminals directly to Odoo Point of Sale registers.

- **[escpos-php](https://github.com/mike42/escpos-php)**  
  Comprehensive PHP driver implementing Epson's ESC/POS protocol for USB, serial, and network thermal receipt printers.

- **[ESCPOS-ThermalPrinter-Android](https://github.com/DantSu/ESCPOS-ThermalPrinter-Android)**  
  Android library for printing receipts, barcodes, and QR codes over Bluetooth, TCP/IP, and USB to ESC/POS printers.

- **[node-escpos](https://github.com)**  
  Modular Node.js driver for controlling USB, serial, Bluetooth, and network thermal receipt printers and cash drawers.

- **[escpos-printer-db](https://github.com/receipt-print-hq/escpos-printer-db)**  
  Community-maintained capability database mapping command profiles for hundreds of ESC/POS thermal receipt printers.

- **[posandbox](https://github.com)**  
  3D virtual POS hardware workbench emulating ESC/POS printers, Adyen payment terminals, cash drawers, and barcode scanners over real wire protocols.

### Additional Strong Open-Source Options

- **[PAX-A920-Emulator](https://github.com)** for browser-based and serial terminal integration testing.
- **[ISO8583-Simulator](https://github.com)** for parsing, building, and testing financial card network transaction messages.
- **[POS-Terminal-Library](https://github.com)** for RS232 serial POS device communication on STM32 and Arduino microcontrollers.
- **[android-emv-nfc-card-reader](https://github.com)** for reading contactless EMV cards and mobile wallets on Android.
- **[EscPosEmulator](https://github.com)** for testing raw ESC/POS receipt printer byte streams without physical paper.

**Frameworks for building custom systems**: Combine **Posnic** or **Open Source Point of Sale** with **node-escpos** / **escpos-php**, **openemv**, and **Raspberry Pi** or **Linux touchscreens** for complete, vendor-independent POS hardware terminals.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- POS hardware and payment processing systems must comply with PCI-DSS, EMVCo, and local fiscal regulations.
- Self-hosted open-source solutions require proper hardware security modules (HSM), P2PE encryption, and network isolation when handling cardholder data.

---

**Made for retail operators, hardware engineers, fintech developers, and open-source builders.**  
Let's make point-of-sale hardware and terminal infrastructure more open, modular, and interoperable.
