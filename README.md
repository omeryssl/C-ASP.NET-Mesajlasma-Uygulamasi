# ASP.NET Messaging Application

## Overview

ASP.NET Messaging Application is a learning project built with C# and ASP.NET Web Forms on .NET Framework 4.7.2. It uses ADO.NET/OleDb to read and write data in a local Microsoft Access database.

The application provides session-based sign-in and a messaging page where a signed-in user can submit a message to a recipient. It also queries message records in which the signed-in user is either the sender or the recipient.

## Main Features

- Username and password sign-in against the local database
- Session-based access to the messaging page
- Redirect to the sign-in page when a session is missing
- Send a message to a recipient username
- Store the sender, recipient, timestamp, and message body
- Load message data associated with the signed-in user

> The current interface does not provide separate inbox and sent-message lists. It displays only the last matching record returned by the current query. User registration is not implemented.

## Technologies

- C#
- ASP.NET Web Forms
- .NET Framework 4.7.2
- ADO.NET
- System.Data.OleDb
- Microsoft Access

## Structure

- Mesajlaşma/SingInUser.aspx — sign-in screen and authentication query
- Mesajlaşma/SessionPage.aspx — session-protected message display and compose form
- Mesajlaşma/App_Data/Database2.accdb — current local Access database artifact
- Mesajlaşma/Web.config — framework and local database connection configuration

This repository uses the ASP.NET Web Site model and does not currently include a solution or project file.

## Prerequisites

- Windows
- Visual Studio with ASP.NET and .NET Framework development tools
- .NET Framework 4.7.2 Developer Pack
- Microsoft Access Database Engine (ACE OleDb provider) with matching process architecture
- A sanitized local demo database compatible with the application

## Installation

1. Clone the repository:

   ~~~text
   git clone https://github.com/omeryssl/C-ASP.NET-Mesajlasma-Uygulamasi.git
   ~~~

2. Open the Mesajlaşma folder as an ASP.NET Web Site in Visual Studio.
3. Confirm that the required .NET Framework and ACE OleDb provider are installed.
4. Use only a sanitized demo database in Mesajlaşma/App_Data.

## Database Setup

The current implementation expects a Microsoft Access database containing the tables used by the sign-in and messaging code. The repository currently includes a database artifact, but it must be reviewed and sanitized before it is treated as safe demo data.

Do not publish a database that contains real usernames, passwords, messages, or personal data. A future documentation-safe version should provide either a sanitized demo database or a schema/setup script with fictional records.

## Configuration

The application reads a named connection string from Mesajlaşma/Web.config. Keep the database reference local to App_Data and do not commit private paths or credentials. Do not place real authentication data in the public demo database.

## How to Run

1. Set SingInUser.aspx as the start page.
2. Start the site with IIS Express from Visual Studio.
3. Sign in with a fictional local demo account created for the sanitized database.
4. Open the messaging page and submit a message to a fictional recipient account.

## Screenshots

No recruiter-facing screenshots are currently committed. Planned images will be stored under docs/images/:

- sign-in.png
- message-view.png
- compose-message.png

## Known Limitations

- No user registration flow
- No separate inbox or sent-message screens
- Only the last matching message is shown by the current UI
- No logout flow
- SQL statements are constructed through string concatenation
- Passwords are compared directly instead of using a password-hashing flow
- A database file is stored in the repository and requires privacy review
- No automated tests
- The UI and previous documentation are Turkish

## Possible Future Improvements

- Parameterize all database commands
- Replace direct password comparison with a safe password-storage approach
- Add a sanitized and reproducible demo database setup
- Display complete message lists with separate inbox and sent views
- Add logout and input validation
- Add automated tests
- Consider migrating from legacy Web Forms after the current learning project is documented

## Project Status

Portfolio learning project demonstrating ASP.NET Web Forms, session-based sign-in, messaging operations, and Microsoft Access integration. The included database contains fictional demo data and is intended only for local development and demonstration.

## Author and Contact

Ömer Yeşil

[GitHub](https://github.com/omeryssl) · [LinkedIn](https://www.linkedin.com/in/omer-yesil-developer/)
