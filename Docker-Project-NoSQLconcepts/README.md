# NoSQLconcepts - Full Docker Project

## Folder Structure

React Frontend:
- client 
  - public (static data)
  - src (includes all frontend components and custom_ace_files for syntax highlighting)
  - Dockerfile

Database Initialisation
- init (includes sql files for each dataset to create tables and insert values)
    - buses
    - euro
    - movie
    - teachers
    - world
    - students
    - airport
    - hospital
    - tool (tables for the tool, e.g. task_areas to store exercise sheet information, task_statements to store exercise descriptions and reference solutions, users

Backend
- server
    - evaluation-tool/sql-query-distance (used for edit-steps and partial points)
    - queries (sql queries for tool functionalities)
    - services (ai tutor evaluator services)
    - index.js (main server file)
    - Dockerfile
 
Set all secrets, credentials, Api keys in .env.sample and rename to .env







