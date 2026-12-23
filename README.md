# DVLD - Driving & Vehicle License Department Management System

A comprehensive desktop application built with **C#** and **Windows Forms** for managing the operations of a Driving & Vehicle License Department. The system follows a clean **3-Tier Architecture** to separate presentation, business logic, and data access.

---

## ✨ Features

- **People Management:** Manage personal details, photos, and contact information (`People`).
- **User & Login Management:** Secure authentication, user accounts, and permissions (`User`, `Login`).
- **Applications Management:** Handle local driving license applications, renewals, and replacements (`Applications`).
- **Drivers Management:** Maintain driver records (`Drivers`).
- **Tests Management:** Manage test types, appointments, and results (`Tests`).
- **Licenses Management:** Issue and track local and international driving licenses (`Licenses`).
- **Global Classes:** Shared utilities and helper classes (`Global Classes`).

---

## 🏗️ Solution Architecture

The solution (`DVLD.sln`) is divided into three main projects following a 3-Tier Architecture:

### 1. Presentation Layer (`DVLD`)
The Windows Forms UI layer containing forms and user controls organized by module:
- `Applications/` - Local and international license applications.
- `Drivers/` - Driver management forms.
- `Global Classes/` - Shared UI helpers and utilities.
- `Licenses/` - License issuance and management.
- `Login/` - Authentication forms.
- `People/` - People management forms.
- `Tests/` - Test scheduling and management.
- `User/` - User management forms.
- `frmMain.cs` & `Program.cs` - Entry point and main dashboard.

### 2. Business Logic Layer (`DVLD_Business`)
Contains the business rules, validation, and logic mapping to the database:
- `clsApplication.cs`, `clsApplicationType.cs`
- `clsCountry.cs`
- `clsDetainedLicense.cs`
- `clsDriver.cs`
- `clsInternationalLicense.cs`
- `clsLicense.cs`, `clsLicenseClass.cs`
- `clsLocalDrivingLicenseApplication.cs`
- `clsPerson.cs`
- `clsTest.cs`, `clsTestAppointment.cs`, `clsTestType.cs`
- `clsUser.cs`

### 3. Data Access Layer (`DVLD_DataAccess`)
Handles direct interaction with the SQL Server database using ADO.NET:
- `clsDataAccessSettings.cs` - Connection string configuration.
- `clsApplicationData.cs`, `ApplicationType.cs`
- `clsCountryData.cs`
- `clsDetainedLicense.cs`
- `clsDriver.cs`
- `clsInternationalLicense.cs`
- `clsLicense.cs`
- `clsLocalDrivingLicenseApplicationData.cs`
- `clsPersonData.cs`
- `clsTest.cs`, `clsTestAppointment.cs`, `clsTestType.cs`
- `clsUserData.cs`
- `LicenseClass.cs`

---

## 🛠️ Tech Stack

- **Language:** C#
- **Framework:** .NET Framework / Windows Forms
- **Database:** Microsoft SQL Server
- **Data Access:** ADO.NET
- **Database Authentication:** Windows Authentication (`Integrated Security=True`)

---

## ⚙️ Prerequisites

- **Visual Studio 2022** (with *.NET desktop development* workload)
- **Microsoft SQL Server** (Express or Developer Edition)
- **SQL Server Management Studio (SSMS)**

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/ModatherBadr/DVLD-Project.git