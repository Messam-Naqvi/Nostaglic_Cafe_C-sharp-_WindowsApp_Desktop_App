# Nostalgic Cafe

A Windows Forms application (C#, .NET Framework) for managing cafe orders. The original description: "A Windows Forms application that allows users to manage orders seamlessly. Users can easily place orders, add new items, and delete existing items."

## What it does

After the start screen you either log in or continue as a guest. The dashboard is built from user controls for the main tasks: placing an order (add items to a cart, quantity and price per line, print the order), adding a menu item, updating an item, and removing an item. Printing uses the `DGVPrinter` class in the project.

Menu data is stored in a SQL Server Express database called `cafe`, accessed through `SqlConnection` in `function.cs`. The connection string is currently commented out in the source and the database schema is not in this repository, so the app can't run from a clean clone without recreating it. The commented strings also name the original developer machines, which you'd replace with your own server name.

## Build

Open `Cafe Management Sys/WindowsFormsApp1.sln` in Visual Studio on Windows, restore the database, set the connection string in `function.cs`, then build and run. The `bin/` and `obj/` folders in the repository are old build output.
