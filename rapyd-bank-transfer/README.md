# CrossSure – Export–Import Payment & Compliance Tracker  

## Overview  

Global trade is complex. Exporters and importers face delays and risks due to fragmented payment systems and compliance bottlenecks. **CrossSure** solves this by simulating an end-to-end **cross-border payment lifecycle** using the **Rapyd Payment API**, combined with **basic compliance checks** and a clean dashboard.  

This project demonstrates how startups like Bluno can streamline payments, reduce operational friction, and give clients real-time visibility into their international transactions.  

- **Backend:** Node.js + Express  
- **Frontend:** Next.js + Tailwind CSS  
- **APIs:** Rapyd Bank Transfer API (sandbox)  

---

## Features  

- **Cross-Border Transfers** – Accept and track international payments.  
- **Compliance Layer** – Simulated AML/KYC checks and risk flags.  
- **Real-Time Tracking** – Payment status updates from initiation to settlement.  
- **Easy Integration** – Use Rapyd APIs to handle country-specific complexities.  
- **Interactive Dashboard** – Clear UI for clients to monitor transactions.  

---

## Use Cases  

1. **Export–Import Workflows** → Track client payments with settlement status.  
2. **Compliance Checks** → Flag risky countries or missing documents.  
3. **Customer Transparency** → Give clients a single dashboard instead of emails.  
4. **E-Commerce Payments** → Enable customers to pay directly via bank transfers.  

---

## Workflow  

1. Client selects **Bank Transfer** as payment method.  
2. **CrossSure** creates a transaction using Rapyd API.  
3. Customer completes the transfer via their bank.  
4. Rapyd sends webhook confirmation.  
5. Dashboard updates → Status + Compliance Result.  

---

## Prerequisites  

- Rapyd Client Portal account  
- Rapyd API Key & Secret Key  
- Node.js & npm installed  
- Basic knowledge of JavaScript, React, and Tailwind CSS  

---

## Installation  

1. Clone the repository:  
   ```bash
   git clone https://github.com/<your-username>/crossSure.git
   cd crossSure
