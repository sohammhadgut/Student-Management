# Student Management System

A simple Student Management System built using C and GTK3 for the graphical user interface.

## Features
- **Add Student**: Add a new student by providing their ID, Name, Age, Course, and GPA.
- **View All Students**: Displays a list of all saved students with their details.
- **Search Student**: Find a student by their ID and view their details.
- **Update Student**: Modify a student's information (Name, Age, Course, GPA) based on their ID.
- **Delete Student**: Remove a student from the records using their ID.

All data is persistently saved to `students.dat`.

## Installation
To compile and run this application, you must install GTK3 on your system. 
Please refer to the `install.md` file for step-by-step instructions for Windows, macOS, and Linux.

## Compilation

To compile the program, open your terminal in the project directory and run:

```bash
gcc student_mgmt.c -o student_mgmt `pkg-config --cflags --libs gtk+-3.0`
```

## Running the Application

After successful compilation, you can run the application with:

```bash
./student_mgmt
```
# Student-Management
