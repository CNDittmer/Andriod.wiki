# Flock Tracker — Final Project Outline

**Developer:** Christopher Dittmer  
**Project:** Android Application Development  
**Platform:** Android Studio  
**Programming Language:** Kotlin  
**Interface:** XML

## I. Project Description

A. Flock Tracker is an Android application designed to help backyard chicken owners manage and organize their flocks.

B. The application allows users to record individual chicken names and breeds.

C. The goal is to provide a simple, convenient, and reliable way to maintain flock information.

## II. Problem Addressed

A. Chicken owners often need to manage information about multiple birds.

B. Traditional paper records can become disorganized, lost, or difficult to update.

C. Flock Tracker provides a centralized digital solution for maintaining flock records.

D. Permanent local storage allows users to access saved information after restarting the application.

## III. Development Platform

A. Android Studio serves as the primary integrated development environment.

B. Kotlin provides the application's programming logic.

C. XML defines the application's user interface.

D. Git and GitHub provide version control, project documentation, and source code management.

## IV. Front-End and Back-End Support

### A. Front-End Development

1. Scrollable vertical interface.
2. Chicken name input field.
3. Chicken breed input field.
4. Add to Flock button.
5. My Flock display section.
6. Confirmation and validation messages.

### B. Back-End Development

1. Kotlin manages application events and user interactions.
2. A Chicken data class represents individual flock records.
3. Input validation prevents incomplete records.
4. SharedPreferences and JSON provide permanent local storage.
5. Saved records are loaded when the application starts.

## V. Application Functionality

A. Users enter a chicken's name and breed.

B. The Add to Flock button processes the information.

C. The application validates both fields.

D. Valid records are added to the flock.

E. The My Flock section displays a numbered list of chickens.

F. Confirmation messages inform users when records are added.

G. Flock information is saved locally and remains available after restarting the application.

## VI. Application Design and Wireframes

### A. Design Objectives

1. Provide a simple and readable interface.
2. Minimize the number of steps required to add a chicken.
3. Display flock information clearly.
4. Support Android devices with different screen sizes through a scrollable layout.

### B. Main Screen Wireframe

```text
+----------------------------+
|        Flock Tracker       |
|                            |
| Keep track of the chickens |
|       in your flock.       |
|                            |
| Chicken Name               |
| [ Enter chicken name     ] |
|                            |
| Breed                      |
| [ Enter chicken breed    ] |
|                            |
| [      Add to Flock      ] |
|                            |
| My Flock                   |
| 1. Henrietta - Rhode       |
|    Island Red              |
+----------------------------+
```

*The chicken record shown is an example.*

## VII. Development Progress and Changelog

### A. Initial Development

1. Created the Android Studio project.
2. Developed the XML interface.
3. Added chicken name and breed input fields.
4. Added the Add to Flock button.

### B. Application Functionality

1. Implemented Kotlin button event handling.
2. Added input validation.
3. Created the flock display.
4. Implemented confirmation messages.

### C. Final Improvements

1. Added persistent local storage.
2. Corrected the application's display name to Flock Tracker.
3. Tested storage by closing and reopening the application.
4. Updated GitHub documentation.

## VIII. Testing and Results

A. Input validation is implemented to prevent empty names and breeds.

B. The application displays chicken records in a numbered list.

C. The permanent storage feature was tested successfully.

D. Saved chicken information remained available after the application was closed and reopened.

## IX. Future Enhancements

A. Edit and delete chicken records.

B. Egg production tracking.

C. Feeding schedules and reminders.

D. Health and medication records.

E. Chicken photographs.

F. Cloud backup and synchronization.

## X. Conclusion

Flock Tracker demonstrates the development of an Android application using Kotlin, XML, event-driven programming, input validation, and persistent local storage.

The application provides a practical foundation for managing backyard chicken flocks and can be expanded with additional features in the future.