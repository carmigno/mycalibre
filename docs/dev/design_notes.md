# Design notes

The main idea for this project is to build a tool that enables me to manage my collection of books.

## Scope

This for the MVP, this should include:

- A system to scan folders for books to add to the metadata store
- (optional) A way to copy and reorganize the books in the managed library
- Metadata management for all the books in the backend
- A system to enrich books metadata automatically
- A frontend showing the books and their metadata, which should enable the users to open the files with their default reader of choice

I would like to start developing the application as a webapp, to then wrap it with a tool to run webapps locally.

For the stack I am thinking first about FastAPI for the backend and React.js for the frontend.

In order to make the application runnable locally, we should then wrap the application in Tauri, and either rewrite the backend in Rust or use pytauri instead.

## Backend api design

In order to do something I am familiar with, I will again go for the service/repository pattern.
Starting from the API, the main object should be the book itself. As a backend database I will just use postgres.

I will need a repository for CRUD to postgres, another one for reading book metadata APIs.

```mermaid
classDiagram
        Book <|-- Metadata
        Book : int id
        Book : str title
        Book : str author

        class Book {
          int id
          str title
          str author
        }

        class Metadata {
          int id  
          date publishing_date
          str publisher 
          str cover_storage_location
          str description
          list[Enum] tags
        }
```
