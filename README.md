# ProductManager

A WinForms (C#) desktop application for managing a product inventory, built as a lab project for the Windows Programming course. This repository covers the topic: **Data Binding & Advanced DataGridView**.

<img width="1260" height="700" alt="image" src="https://github.com/user-attachments/assets/8dcaaa1f-0b4d-4a9b-a8ca-21186bd0aa31" />

## Overview

ProductManager lets users manage a list of products stored in memory. Beyond the basic CRUD features, this project focuses on how data binding works in WinForms and on getting the most out of `DataGridView`: clean formatting, strict selection behavior, and click-to-sort columns.

## Features

### Core features
- **Product model**: `Product` class with `MaSP`, `TenSP`, `LoaiSP`, `DonGia`, `SoLuong`, `NgayNhap`, `ConKinhDoanh`, `DuongDanAnh`
- **In-memory storage** using `BindingList<Product>` bound through a `BindingSource`
- **Sample data**: at least 3 products loaded when the form opens
- **Basic operations**: Add, Edit, Delete, Search, and Refresh

### Advanced features
- **DataGridView configuration**
  - `ReadOnly = true` to prevent direct editing in the grid
  - `SelectionMode = FullRowSelect` to select an entire row
  - `MultiSelect = false` to allow only one row at a time
- **Column formatting**
  - `DonGia` shown as currency with thousand separators (e.g. `1,500,000 VNĐ`)
  - `NgayNhap` shown as `dd/MM/yyyy`
- **Column sorting**: click the header of `DonGia` or `SoLuong` to sort the data

## Topics Studied

1. **`List<T>` vs `BindingList<T>` vs `BindingSource`**: how they differ and when to use each
2. **Why the UI refreshes automatically** when the underlying data changes (change notifications via `IBindingList` / `ListChanged`)
3. **The role of `BindingSource`** as a mediator between data and controls
4. **How the sorting logic works**, with a code walkthrough

## Tech Stack

| Item | Details |
|------|---------|
| Language | C# |
| Framework | .NET (Windows Forms) |
| IDE | Visual Studio, Jetbrains Rider |
| Storage | In-memory (no database) |

## Getting Started

```bash
git clone https://github.com/PhungNgocMinh/Lab06_programing-on-windows.git
cd Lab06_programing-on-windows
```

1. Open `ProductManager.sln` in Visual Studio
2. Build the solution (`Ctrl + Shift + B`)
3. Run the app (`F5`)

**Depedencies note:** The program's solution is using the .NET Framework 4.7.2.
If your IDE cannot run the program, resolve this by installing the **.NET Framework 4.7.2 Developer Pack** at https://aka.ms/msbuild/developerpacks.

## Project Structure

```
ProductManager/
├── Model/
│   └── Product.cs
├── Data/
│   ├── ProductRepository.cs
│   └── SampleData.cs
├── Forms/
│   ├── MainForm.cs
│   └── MainForm.designer.cs
├── Program.cs
└── ProductManager.csproj
```
## Task Assignment

| No. | Task |
| --- | --- |
| 1 | Create the `Product` class with properties: `MaSP`, `TenSP`, `LoaiSP`, `DonGia`, `SoLuong`, `NgayNhap`, `ConKinhDoanh`, `DuongDanAnh` |
| 2 | Manage the in-memory product list with `List`, `BindingList` or `BindingSource`; manage the GitHub repository (merge source code, testing) |
| 3 | Initialize at least 3 sample products when the form opens |
| 4 | Implement the basic operations: Add, Edit, Delete, Search and Refresh |
| 5 | Research report: Data Binding in C# WinForms. Compare `List<T>`, `BindingList<T>` and `BindingSource`, and explain why the UI redraws when the underlying data changes |
| 6 | Configure `DataGridView`: `ReadOnly`, `FullRowSelect`, `MultiSelect = false` |
| 7 | Column formatting: show `DonGia` as currency with thousand separators (VNĐ), show `NgayNhap` as `dd/MM/yyyy` |
| 8 | Click-to-sort on column headers (`DonGia`, `SoLuong`) |

### Workload per member

| Member | Tasks |
| --- | --- |
| [@me](https://github.com/PhungNgocMinh) | 2, 8 |
| [@AcesReturn](https://github.com/AcesReturn) | 1, 7 |
| [@dangtanphat](https://github.com/dangtanphat2007-cloud) | 3, 6 |
| N.M.H | 4, 5 |
