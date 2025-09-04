# APEX SOAP Call Procedure for BI Publisher Report

This repository contains a PL/SQL procedure (`run_bip_report`) that demonstrates how to call an Oracle BI Publisher report via **SOAP Web Services** in **Oracle APEX**, parse the response, and merge the results into a database table.

---

## 🚀 Features
- Calls BI Publisher reports using **SOAP request**.
- Handles **Base64 encoded report output** (CSV).
- Parses CSV data into rows and columns using `apex_data_parser`.
- Performs **MERGE (UPSERT)** into a target table.
- Uses **APEX credentials** for secure authentication.

---

## 📌 Prerequisites
- Oracle Database with **APEX installed**.
- Access to **BI Publisher SOAP Web Services**.
- A valid **APEX Web Credential** (`Cred_call` in example).
- A target table to merge data into (replace `YOUR_TARGET_TABLE`).

---
