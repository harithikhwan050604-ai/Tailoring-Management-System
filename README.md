# 🪡 StitchMaster – Tailoring Management System

## 📌 Overview
StitchMaster is an integrated database management system developed for Kedai Jahit Hasyim Sdn Bhd to digitize their traditional bespoke tailoring operations. The system transitions manual, paper-based record-keeping into a single relational ecosystem—unifying customer profile and measurement logging, staff role assignments, material indexing, and live order pipeline tracking.

## 🎯 Problem Statement
Kedai Jahit Hasyim historically relied on manual, handwritten tracking methods, presenting multiple operational challenges as business scaled:
* **Manual & Disconnected Processes:** Information silos led to slower daily operations, delayed tracking, and poor data transparency.
* **Data Redundancy:** Keeping detached duplicate records for orders and clients created data inconsistencies across books.
* **Human Errors:** Manual logging of fine physical specifications caused missed measurements, incorrect order details, or mismatched tailor allocations.
* **Security & Recovery Risks:** Sensitive client metrics and contact data stored on paper sheets were vulnerable to loss, theft, or physical destruction.

## 🏗️ System Architecture
The relational database architecture is structured into a fully normalized **3NF Relational Schema** mapping out the following operational layers:

### 1. Database Entities & Relationships
* **Customer Layer:** Captures contact information and complete physical apparel dimensions (`c_id`, `shoulder`, `chest`, `waist`, `hip`, etc.).
* **Staff Layer (Supertype/Subtype):** Uses an inheritance paradigm to manage employees (`staff_id`) split into **Managers** (handling administrative oversight) and **Tailors** (tracking specific production expertise and experience).
* **Material & Design Index:** Centralizes available options with `Fabric` (tracking type and composition) and `Design` entities.
* **Order Pipeline & Workflow Tracking:** Acts as a central junction mapping specific customers to custom fabrics, design descriptions, and assigned tailors. It links directly to a `Status Records` table to track dynamic states (e.g., *Pending*, *In Progress*, *Completed*) over time.

### 2. Implementation Specifications
* **DDL (Data Definition Language):** Structural instantiation leveraging sequence-driven Oracle SQL tables, complex attributes constraints, primary keys, and cascading foreign key integrity rules.
* **DML (Data Manipulation Language):** Built-in transactional pathways handling data adjustments via optimized `SELECT`, `INSERT`, `UPDATE`, and `DELETE` queries.
* **Advanced Aggregations:** Complex reporting scripts built to handle inner/left multi-table joins, conditional string parsing, date manipulation metrics, and group-by counts for operational analytics.

## 📊 Key Features
* **Measurement Tracking Vault:** Provides structural indexing of exact consumer dimensional patterns to avoid revision or measurement errors.
* **Live Order Lifecycle Management:** Allows active status updates that trigger automated customer email alerts when garments are finalized.
* **Analytical Dashboard Reporting:** Renders visual data analytics measuring individual tailor fulfillment speeds, monthly order velocity, and overall fabric inventory trend popularities.

## 🛠️ Tools & Technologies
* **Database Systems:** Oracle SQL Application Express (APEX), Relational Database Management Systems (RDBMS)
* **Methodologies:** 3NF Normalization, Systems Architecture Modeling, Entity-Relationship Diagramming (ERD)

## 👥 Authors
* **Harith Ikhwan bin Suhaimi** (2023226656)
