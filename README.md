# Mission 11: Online Bookstore

**Author:** Tyler Mitton  
**Course:** IS 413  

## Project Overview
This project is a full-stack web application designed to manage and display an online bookstore's inventory. It replicates the core foundational features of an e-commerce catalog, complete with a robust backend API and a dynamic frontend interface. 

The application connects to a populated SQLite database containing a collection of books, displaying their details (Title, Author, Publisher, ISBN, Category, Page Count, and Price). It features server-side pagination (displaying 5 books per page) and dynamic sorting capabilities to ensure optimal performance and user experience.

## Tech Stack
* **Backend:** ASP.NET Core Web API (C#)
* **Frontend:** React (TypeScript) built with Vite
* **Database:** SQLite
* **ORM:** Entity Framework Core (Database-First approach)
* **Styling:** Bootstrap

## Features
* **Dynamic Pagination:** Server-side logic to efficiently load books 5 at a time, generating dynamic page links on the frontend.
* **Custom Sorting:** Users can sort the book catalog alphabetically by title.
* **Clean Architecture:** Strict separation of concerns between the API and the React client.

## Getting Started

### Prerequisites
* [.NET 8 SDK](https://dotnet.microsoft.com/download) (or newer)
* [Node.js](https://nodejs.org/)

### Running the Backend (API)
1. Navigate to the backend directory:
   ```bash
   cd backend