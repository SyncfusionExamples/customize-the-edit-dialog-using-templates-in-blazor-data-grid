# Customize the Edit Dialog Using Templates in Blazor Data Grid

## Overview

This sample demonstrates how to customize the edit dialog of the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) by using dialog templates and embedding multiple editor components within the editing form. The implementation uses custom editors such as TextBox, NumericTextBox, AutoComplete, DatePicker, and DropDownList inside the dialog template to provide a tailored data-entry experience. The grid displays order data through an `OrderDetails` model and supports dialog-based record editing. An action handler is also used to detect add operations and dynamically adjust dialog behavior when creating new records.

## Features

- Uses the Syncfusion Blazor DataGrid with dialog-based editing.
- Customizes the edit dialog through a template instead of the default editor layout.
- Integrates Syncfusion `TextBox` components for text input fields.
- Integrates Syncfusion `NumericTextBox` components for numeric fields.
- Integrates Syncfusion `AutoComplete` components for assisted text selection.
- Integrates Syncfusion `DatePicker` components for date editing.
- Integrates Syncfusion `DropDownList` components for predefined selections.
- Uses an `OrderDetails` data model containing fields such as `OrderID`, `CustomerID`, `Freight`, `ShipCity`, `OrderDate`, `ShipName`, `ShipCountry`, and `ShipAddress`.
- Maintains editable order records using an in-memory `List<OrderDetails>` collection.
- Implements `OnActionBeginHandler(ActionEventArgs args)` to identify add operations and update the `IsAddNew` state when `RequestType` equals `Action.Add`. 【2-671b11】

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomizingEditDialog.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomizingEditDialog.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project structure

- `CustomizingEditDialog.csproj` — the Blazor WebAssembly app project (`net10.0`).
- `Program.cs` — app entry point; registers Syncfusion Blazor services.
- `App.razor` / `_Imports.razor` — root component and global using directives.
- `Layout/` — `MainLayout.razor` and `NavMenu.razor` shared layouts.
- `Pages/Index.razor` — contains the DataGrid implementation, dialog template configuration, custom editor components, sample order data, `OrderDetails` model, and `OnActionBeginHandler` logic.
- `wwwroot/index.html` — hosts the app and references the Syncfusion theme and scripts.

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid Editing documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/dialog-editing

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
