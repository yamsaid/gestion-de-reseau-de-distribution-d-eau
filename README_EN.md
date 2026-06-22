![header](https://capsule-render.vercel.app/api?type=cylinder&color=0:16213e,100:0f3460&height=180&text=Water%20Distribution%20System%20Management%20Application&fontSize=20&fontColor=ffffff&desc=Database%20Design%20|%20Microsoft%20Access%20|%20Merise%20Methodology%20|%20Infrastructure%20Management&descSize=15&descAlignY=75)

<p align="center">

<img src="https://img.shields.io/badge/Microsoft%20Access-RDBMS-A4373A?style=for-the-badge&logo=microsoft-access&logoColor=white"/>

<img src="https://img.shields.io/badge/Method-Merise-0078D7?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Domain-Water%20Distribution-1E90FF?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Database-Relational-success?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge"/>

</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

<p align="center">
  <a href="README.md">
    <img src="https://img.shields.io/badge/🇫🇷%20Français-2d6a4f?style=for-the-badge" alt="French Version"/>
  </a>

  <a href="#">
    <img src="https://img.shields.io/badge/🇬🇧%20English-1d3557?style=for-the-badge" alt="English Version"/>
  </a>
</p>

# Executive Summary

*Efficient management of water distribution infrastructures is a major challenge for technical services responsible for supplying water to communities. A structured organization of information related to installations, networks, meters, consumption records, and maintenance operations is essential to ensure reliable monitoring of the system.*

*This project focuses on the design and implementation of a relational database dedicated to the management of a water distribution network. The study follows the Merise methodology, moving from the Conceptual Data Model (CDM) to the Logical Data Model (LDM), before operational implementation in Microsoft Access.*

*The developed application supports the management of customers, consumption records, installations, network sections, meters, repairs, and reporting tools for operational monitoring and decision support.*

### 🚀 Key Achievements

✔ Complete design of the Conceptual Data Model (CDM)

✔ Transformation of the CDM into a Logical Data Model (LDM)

✔ Database implementation in Microsoft Access

✔ Management of hydraulic infrastructures and installations

✔ Customer and meter management

✔ Recording of annual water consumption

✔ Repair and maintenance management

✔ Development of interactive forms

✔ Generation of invoices and reporting documents

✔ Dashboard and indicator implementation

**Skills Applied:** Relational databases, Merise methodology, Microsoft Access, data modeling, application design, hydraulic network management, forms, queries, macros, and reporting.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 📌 Background

Water distribution systems rely on interconnected infrastructures including installations, pipeline sections, nodes, meters, and customers.

Managing these infrastructures requires a well-structured information system capable of tracking water consumption, network maintenance, and customer billing activities.

In this context, implementing a relational database provides an efficient solution for centralizing information and facilitating operational decision-making.

> 💡 **Research Problem**
>
> How can a database be designed to efficiently manage infrastructures, subscribers, water consumption records, and maintenance operations within a water distribution network?

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🎯 Objectives

### General Objective

Design and implement a management application for a water distribution system based on a relational database.

### Specific Objectives

- Identify system entities and relationships.
- Build the Conceptual Data Model (CDM).
- Develop the Logical Data Model (LDM).
- Implement the database in Microsoft Access.
- Develop management forms.
- Automate operations through queries and macros.
- Generate monitoring reports and invoices.
- Facilitate consumption analysis and maintenance management.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🗂️ Data

<table>

<tr>

<td width="35%" valign="top">

<h3 align="center">Main Entities</h3>

| Entity | Description |
|----------|------------|
| Installation | Water supply infrastructure |
| Node | Network connection point |
| Section | Pipeline segment |
| Meter | Customer water meter |
| Customer | Network subscriber |
| Consumption | Annual water consumption |
| Repair | Network maintenance operation |

</td>

<td width="65%" valign="top">

<h3 align="center">Main Variables</h3>

| Variable | Description |
|-----------|------------|
| `idInst` | Installation identifier |
| `idN` | Node identifier |
| `idS` | Section identifier |
| `idCompt` | Meter identifier |
| `customerAddress` | Customer address |
| `customerName` | Customer name |
| `quantity` | Annual consumption |
| `year` | Consumption year |
| `failureType` | Type of failure |
| `repairDate` | Repair date |

</td>

</tr>

</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🔬 Methodology

```text
Analysis of the Real System
        │
        ▼
Identification of Entities
and Relationships
        │
        ▼
Construction of the
Data Dictionary
        │
        ▼
Conceptual Data Model
(CDM)
        │
        ▼
Transformation into
Logical Data Model (LDM)
        │
        ▼
Table Creation
in Microsoft Access
        │
        ▼
Relationship Definition
        │
        ▼
Query Development
        │
        ▼
Form Development
        │
        ▼
Reports and Macros
        │
        ▼
Final Application
```

### Project Stages

#### 1. Conceptual Modeling

Identification of entities, attributes, and relationships within the water distribution system.

#### 2. Logical Design

Transformation of the conceptual model into a relational schema compatible with Microsoft Access.

#### 3. Implementation

Creation of tables, relationships, and integrity constraints.

#### 4. Application Development

Design of management and consultation forms.

#### 5. Reporting

Implementation of reports and printing functionalities.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🛠️ Technical Stack

<p align="center">

<img src="https://img.shields.io/badge/Microsoft%20Access-Database-A4373A?style=flat-square"/>

<img src="https://img.shields.io/badge/Merise-Modeling-0078D7?style=flat-square"/>

<img src="https://img.shields.io/badge/CDM-Conceptual%20Design-success?style=flat-square"/>

<img src="https://img.shields.io/badge/LDM-Relational%20Design-success?style=flat-square"/>

<img src="https://img.shields.io/badge/Queries-Analysis-1E90FF?style=flat-square"/>

<img src="https://img.shields.io/badge/Forms-Interface-1E90FF?style=flat-square"/>

<img src="https://img.shields.io/badge/Reports-Printing-1E90FF?style=flat-square"/>

<img src="https://img.shields.io/badge/Macros-Automation-1E90FF?style=flat-square"/>

</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 📊 Application Features

<table>

<tr>

<td width="50%" valign="top">

<h3>Operational Management</h3>

- Customer management
- Meter management
- Installation management
- Section management
- Repair management
- Consumption management

</td>

<td width="50%" valign="top">

<h3>Analysis and Reporting</h3>

- Dashboard
- Statistical queries
- Cross-analysis
- Data visualization
- Invoice printing
- Summary reports

</td>

</tr>

</table>

## Screenshots

### Conceptual Data Model (CDM)

![CDM](img/mcd.png)

### MLD

![mld](img/mld.png)

### Table Relationships

![Relationships](img/relation.png)

### Login Form

![Login](img/login.png)

### Main Menu

![Main Menu](img/accueil.png)

### Consumption Management

![Consumption](img/fntes.png)

### Statistics and Indicators

![Statistics](img/image.png)

### Invoice Printing

![Invoice](img/recu.png)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 💡 Analytical Features

### Consumption Monitoring

The application allows recording and monitoring annual water consumption for subscribers.

### Network Maintenance

Repair operations and failure types can be recorded to ensure proper monitoring of the network.

### Advanced Search

Forms include filtering and search functionalities based on multiple criteria.

### Billing Management

Reports enable the printing of customer invoices and summary documents.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🌍 Potential Applications

This solution can be adapted for:

- Water utility companies.
- National water agencies.
- Local governments.
- Rural water supply projects.
- Community water management systems.
- Infrastructure management organizations.
- Public utility billing systems.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# ⚠️ Limitations

> [!WARNING]
>
> This project was developed within an academic framework and some functionalities may evolve in future operational versions.

> [!WARNING]
>
> Dashboards and advanced analyses remain dependent on the quality of the data entered into the system.

> [!WARNING]
>
> Some visualization features are not available across all application modules.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 🧠 Skills Developed

| Domain | Skills |
|----------|------------|
| Databases | Relational Modeling |
| Merise | CDM, LDM |
| Microsoft Access | Tables, Relationships |
| SQL | Query Development |
| Application Development | Forms and Reports |
| Automation | Macros |
| Analytics | Indicators and Reporting |
| Data Management | Database Administration |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 👥 Developed By

<table align="center">

<tr>

<td align="center">

<b>YAMEOGO Saïdou</b><br/>
<sub>Bachelor's Degree in Statistical Analysis</sub><br/>

<a href="[YOUR_GITHUB_LINK]">

<img src="https://img.shields.io/badge/GitHub-yamsaid-181717?style=flat-square&logo=github"/>

</a>

</td>

</tr>

</table>

## Academic Supervision

<table align="center">

<tr>

<td align="center">

<b>ZEMBA René</b><br/>
<sub>Statistician Economist Engineer</sub><br/>
<sub>Lecturer</sub>

</td>

</tr>

</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 📁 Project Structure

```text
📦 water-distribution-management/
│
├── README.md
├── Report.pdf
│
├── Access_Database/
│   └── Water_Distribution_Management.accdb
│
├── Images/
│   ├── cdm.png
│   ├── relationships.png
│   ├── login.png
│   ├── menu.png
│   ├── consumption.png
│   ├── statistics.png
│   └── invoice.png
│
└── Documentation/
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 📄 Read the Report

<p align="center">

![Cover](img/cover.png)

</p>

<p align="center">

<a href="[YOUR_REPORT_LINK]">

<img src="https://img.shields.io/badge/Read%20the%20Report-PDF-red?style=for-the-badge&logo=adobeacrobatreader&logoColor=white"/>

</a>

</p>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

# 📚 References

- Merise Methodology for Information System Design.
- Microsoft Access Documentation.
- Elmasri, R., & Navathe, S. *Fundamentals of Database Systems*.
- Date, C. J. *An Introduction to Database Systems*.
- Relational Database Management Systems Course Materials.
- Microsoft Access and SQL Documentation.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:4facfe,100:00f2fe&height=3" width="100%"/>

<p align="center">

<sub>
Project completed as part of the Database Systems course — ISSP · Joseph Ki-Zerbo University · Burkina Faso 🇧🇫
</sub>

</p>

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:16213e,100:0f3460&height=100&section=footer)