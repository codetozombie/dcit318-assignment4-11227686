<div align="center">

# DCIT318 Assignment 4 – Medical & Pharmacy Management WinForms Suite

Two C# .NET Framework 4.7.2 Windows Forms applications:

| App | Purpose |
|-----|---------|
| Medical App | Manage doctors, patients and appointments (create / list / update / delete, conflict prevention). |
| Pharmacy App | Manage pharmacy inventory (CRUD via stored procedures: add medicine, search, update stock, record sales). |

</div>

## 1. Repository Structure

```
Medical App/
	App.config
	*.cs (Forms: Main Menu, Doctor List, Book Appointment, Manage Appointments, Update Appointment)
	DatabaseHelper.cs
	ComboBoxItem.cs
	screenshots/ (UI & DB screenshots: win1..win7, db1..db3)

Pharmacy_App/
	App.config
	Form1.* (single consolidated UI form)
	screenshots/ (UI workflow images)
```

## 2. Medical App – Features
Key forms & logic:
* `Form1` (Main Menu) – entry point; tests DB connectivity on load.
* `DoctorListForm` – (code not shown above) lists available doctors (Availability flag).
* `AppointmentForm` – books appointments: populates doctors (available only) & patients, validates future date, prevents double‑booking (conflict check COUNT on same DoctorID + DateTime).
* `ManageAppointmentsForm` – grid view of all appointments joined with doctor & patient names; filter by patient; delete & open update dialog.
* `UpdateAppointmentForm` – reschedules existing appointment & edits notes (future date validation).
* `DatabaseHelper` – centralizes connection string + connectivity test.

Validation / Safety:
* Future date enforcement on create & update.
* Conflict detection before insert.
* RowFilter for patient filtering (in‑memory after initial load).

## 3. Pharmacy App – Features
Single multi‑section form (`Form1`) with the following operations (all via stored procedures):
* LoadAllMedicines – fills grid and formats columns.
* AddMedicine – validates name/category/price/quantity then inserts.
* SearchMedicines – fuzzy search by name or category.
* UpdateStock – adjusts quantity for selected medicine.
* RecordSale – records sale & (expected) stock decrement in DB layer.
* DataGrid row click auto‑populates MedicineID for quick operations.

Validation / UX touches:
* Strong front‑end validation messages (MessageBox prompts).
* Currency formatting for Price column, dynamic window title shows selection.

## 4. Target Framework & Dependencies
Both projects target **.NET Framework 4.7.2**.

Medical App NuGet packages:
* EntityFramework 6.5.1
* Microsoft.Configuration.ConfigurationBuilders.Base 3.0.0
* Microsoft.Configuration.ConfigurationBuilders.UserSecrets 3.0.0

Pharmacy App uses only standard .NET Framework assemblies (no EF; direct ADO.NET + stored procedures).

## 5. Database Configuration
### 5.1 Connection Strings
Edit each `App.config` to match your SQL Server instance.

Medical App expects a named connection string key `MedicalDB`:
```xml
<connectionStrings>
	<add name="MedicalDB" connectionString="Server=YOUR_SERVER;Database=MedicalDB;Integrated Security=true;" providerName="System.Data.SqlClient" />
</connectionStrings>
```

Pharmacy App uses a hard‑coded string inside `Form1.cs` – update `connectionString` constant (recommended: move to App.config for production):
```csharp
private readonly string connectionString = @"Server=YOUR_SERVER;Database=PharmacyDB;Integrated Security=true;";
```

### 5.2 Suggested MedicalDB Schema (Inferred)
```
Doctors(DoctorID INT PK IDENTITY, FullName NVARCHAR(100), Specialty NVARCHAR(100), Availability BIT)
Patients(PatientID INT PK IDENTITY, FullName NVARCHAR(100), ...optional fields...)
Appointments(AppointmentID INT PK IDENTITY, DoctorID INT FK, PatientID INT FK,
						 AppointmentDate DATETIME, Notes NVARCHAR(500) NULL)
```
Indexes:
* IX_Appointments_DoctorDate ON Appointments(DoctorID, AppointmentDate) UNIQUE (prevents duplicate slots)

### 5.3 Suggested PharmacyDB Schema & Stored Procedures (Inferred)
```
Medicines(MedicineID INT PK IDENTITY, Name NVARCHAR(150), Category NVARCHAR(100), Price DECIMAL(10,2), Quantity INT)
Sales(SaleID INT PK IDENTITY, MedicineID INT FK, QuantitySold INT, SaleDate DATETIME DEFAULT GETDATE())
```
Stored Procedures (names from code):
* GetAllMedicines
* AddMedicine(@Name,@Category,@Price,@Quantity)
* SearchMedicine(@SearchTerm)  -- should search Name OR Category LIKE '%' + @SearchTerm + '%'
* UpdateStock(@MedicineID,@Quantity)
* RecordSale(@MedicineID,@QuantitySold)  -- should insert into Sales and decrement stock atomically (BEGIN TRAN)

## 6. Build & Run
1. Open the solution(s) in Visual Studio (either root or open each `.sln`).
2. Restore NuGet packages (Medical App) – Visual Studio will prompt / right‑click solution > Restore.
3. Adjust connection strings (Section 5).
4. Create databases & tables + stored procedures as outlined (or adapt to existing schemas).
5. Set the desired project as Startup Project and press F5 / Start.

Troubleshooting:
* If the Medical App shows connection failure at startup, verify `MedicalDB` connection string key.
* Ensure stored procedures exist before running Pharmacy App (no EF migrations here).
* EntityFramework is referenced but current Medical App code uses direct ADO.NET; EF config must remain for build (or can be removed if unused).

## 7. Key Code Snippets (Logic Highlights)
Conflict check before inserting appointment (from `AppointmentForm`):
```sql
SELECT COUNT(*) FROM Appointments WHERE DoctorID = @DoctorID AND AppointmentDate = @AppointmentDate;
```
Filtering appointments by patient (in-memory DataView RowFilter) after initial join load.

## 8. Screenshots
Medical App (`Medical App/screenshots/`):
* UI Windows: `win1.png` .. `win7.png` (main menu, doctor list, book form, manage grid, update dialog, etc.)
* Database views: `db1.png` `db2.png` `db3.png` (schema / data samples)

Pharmacy App (`Pharmacy_App/screenshots/`): sequential UI workflow images showing listing, adding, searching, updating stock, recording sale.

> Tip: In GitHub Markdown you can embed for documentation (example):
> `![Medical Main Menu](Medical%20App/screenshots/win1.png)`

## 9. Possible Improvements / Next Steps
* Migrate hard‑coded Pharmacy connection string to `App.config` + optional user secrets.
* Introduce Repository layer or EF for Medical App to leverage Entity Framework already referenced.
* Add input normalization (trim & casing) and strong parameter length checks.
* Add logging (e.g., NLog) for exception diagnostics instead of only MessageBox.
* Unit tests (logic extracted into services) – currently UI‑bound.
* Concurrency: add unique constraint & transaction around conflict check + insert (currently race condition window).

## 10. License / Academic Use
This project appears to be coursework (DCIT318). Reuse responsibly and attribute if referencing.

---
Maintainer: 11227686
Feel free to open issues or suggestions for enhancements.
