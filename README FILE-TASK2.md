**# Municipal Services - ASP.NET MVC (Task 2 Implementation)**



\## Project Overview

This is an ASP.NET MVC Core web application (C#): "Report Issues" for a Municipal Services Application. 

It is inspired by eThekwini municipal features (fault reporting, notifications, events). 

The app stores issue data in a custom in-memory data structure (no SQL or other DB used) and allows attachments to be saved on server disk.



**## Features Implemented**

\- Main Menu with three tasks:

&nbsp; - Report Issues (implemented)

&nbsp; - Local Events and Announcements (disabled; shows "Under construction" popup)

&nbsp; - Service Request Status (disabled; shows "Under construction" popup)

\- Report Issues:

&nbsp; - Location, Category, Description fields (required).

&nbsp; - File attachments (JPG/PNG/GIF/PDF/DOCX allowed; max 5MB each).

&nbsp; - Engagement UI: progress bar and encouraging messages that update as fields are filled.

&nbsp; - After submit a confirmation (Issue Reference) is shown.

\- File storage: uploaded files saved at `App\_Data/Uploads`.

\- In-memory storage: custom, non-generic `CustomHashMap` that stores `Issue` objects.

\- Issues list and details pages: view all submitted issues, view details and attachments.

\- Client and server-side validation with helpful error messages.

\- Error handling: invalid files skipped, required fields enforced.



**## Project structure**

\- `Models/Issue.cs` — issue model.

\- `Data`:

&nbsp; - `IssueNode.cs` — linked list node for Issue.

&nbsp; - `IssueLinkedList.cs` — non-generic singly linked list specialized for Issue.

&nbsp; - `CustomHashMap.cs` — non-generic hash map (array of IssueLinkedList buckets).

\- `App\_Start/IssueStore.cs` — static single instance of the store.

\- `Controllers/IssuesController.cs` — handles submit, list, details.

\- `Views` — Razor views for home, report, list, details.

\- `App\_Data/Uploads` — where attachments are saved.

\- `Content/Images` — store your sample images (e.g., `municipal\_sample.jpg`, `placeholder\_thumb.png`).



**## How to compile \& run**

1\. Open Visual Studio 2022 (or 2019). Create a new \*\*ASP.NET Web Application (.NET Framework)\*\* and choose \*\*MVC\*\*. Replace/add the code files listed above into appropriate folders.

2\. Ensure `System.Web`, `System.Web.Mvc` and appropriate references exist (default in MVC template).

3\. Add `App\_Data/Uploads` folder and `Content/Images` folder. Place placeholder images in `Content/Images`:

&nbsp;  - `municipal\_sample.jpg` (used on home page)

&nbsp;  - `placeholder\_thumb.png` (used when no media)

4\. In `Global.asax` (Application\_Start), add:

&nbsp;  ```csharp

&nbsp;  protected void Application\_Start()

&nbsp;  {

&nbsp;      AreaRegistration.RegisterAllAreas();

&nbsp;      RouteConfig.RegisterRoutes(RouteTable.Routes);

&nbsp;      // seed store

&nbsp;      MunicipalServices.App\_Start.IssueStore.Seed();

&nbsp;  }

5\. Build (Ctrl+Shift+B) and Run (F5). The application runs in IIS Express by default.

6\. Navigate to Home and click Report Issues.



**## Data persistence \& limitations**



\-The app stores data in memory via CustomHashMap. When the server restarts, issues are lost. File uploads persist on disk. 

To persist data across restarts, a simple file-based serializer (JSON export/import) has been added that uses System.IO and Newtonsoft.Json 

to save the GetAll() array on Application\_End and reload on Application\_Start.

\-The current CustomHashMap uses string.GetHashCode(); collisions are handled by separate chaining (linked lists).



**Security \& validation**



\-File types and size are validated. For production, strengthen:



--Proper virus scanning for uploaded files.



--Store uploads outside of web root or protect access via controller streaming.



--Rate limiting and CAPTCHA to avoid spam.



--Authentication/authorization if you want only logged-in users to submit.



**How to test**



\-Submit an issue with and without attachments.



\-Click "Local Events" or "Service Request Status" to see the under-construction message/feedback.



\-Go to "View Reports" to see the custom list and click a report to view details.



**------------------------------------------------------------------------------References-----------------------------------------------------------------------------**



eThekwini Mobile App — Google Play \& App Store pages (features: fault reporting, news, maps).



