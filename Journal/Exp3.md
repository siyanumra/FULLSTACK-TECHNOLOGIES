---
date: 2026-12-21
tags:
- javascript
- html
- css
- arrays
- objects
- functions
- dom
- json
- github-pages
title: JavaScript Experiment -- Student Record Explorer
---

# Day 3: JavaScript Experiment -- Student Record Explorer

**Date:** 21 December 2026\
**Activity:** Design, implementation, testing and deployment of a
Student Record Explorer using HTML, CSS and vanilla JavaScript

## 1. What I learned

In this experiment, I worked on my first practical JavaScript
application. The aim was to understand how JavaScript can make a webpage
interactive and how student records can be managed without using a
database.

At the beginning, I was familiar with the basic HTML structure, but I
did not clearly understand the purpose of a separate JavaScript file.
During the experiment, I learned that HTML defines the elements on a
webpage, CSS controls their appearance, and JavaScript provides the
logic and behaviour.

### 1. JavaScript files and connecting JavaScript to HTML

I learned that a `.js` file contains JavaScript instructions. It can be
connected to an HTML page using a script element:

``` html
<script src="script.js"></script>
```

I understood that the browser loads and executes the JavaScript file so
that the webpage can respond to user actions.

### 2. Variables, arrays and objects

I used a JavaScript array named `students` to hold student records while
the application was running.

Each student was represented as an object containing properties such as
ID, name, subject and mark. This helped me understand how objects
represent individual records and how arrays can hold multiple objects.

### 3. Functions and event handling

I learned that functions are reusable blocks of code that perform
specific tasks. I used event listeners to respond to actions such as
submitting the student form, typing in the search field and clicking a
Delete button.

I also learned why `event.preventDefault()` is used when handling form
submission: it prevents the browser's normal form submission from
refreshing the page.

### 4. DOM manipulation

I learned how JavaScript can access and update HTML elements through the
Document Object Model (DOM). I used methods such as
`document.getElementById()` and created table elements dynamically so
that student records could be displayed.

### 5. Array and string methods

During the implementation, I practised several built-in JavaScript
methods:

-   `push()` to add a student object to the array.
-   `filter()` to search for matching records and remove a selected
    record.
-   `forEach()` to display records.
-   `map()` to obtain student marks.
-   `reduce()` to calculate the total marks.
-   `every()` to validate imported records.
-   `trim()` to remove unnecessary spaces.
-   `toLowerCase()` to make searching case-insensitive.
-   `includes()` to check whether a name or subject contains the search
    text.

### 6. Calculating student statistics

I learned how to calculate the total number of students, average marks
and highest mark from an array of student objects.

For example, when the marks were 80, 90 and 89:

-   Total students = 3
-   Average marks = (80 + 90 + 89) / 3 = 86.33
-   Highest mark = 90

This helped me understand how array methods can be used for simple data
analysis.

### 7. JSON and browser file handling

I learned that JSON (JavaScript Object Notation) is a text format used
to represent and exchange structured data.

I used:

-   `JSON.stringify()` to convert the student array into JSON text for
    export.
-   `JSON.parse()` to convert imported JSON text into JavaScript data.
-   The browser File API to read a selected file.
-   `Blob` and `URL.createObjectURL()` to prepare a downloadable JSON
    file.
-   `try...catch` and validation checks to handle invalid imported data.

I understood that JSON files provide a way to save and restore records
without connecting the application to a database.

### 8. GitHub Pages

I learned how a static website can be published using GitHub Pages. I
created a public repository, uploaded the project files and configured
deployment from the `main` branch and the root folder.

This gave me practical experience in making a web project accessible
through an online link.

## 2. What I built / tried

The main practical task was to develop a **Student Record Explorer**
using HTML, CSS and plain JavaScript.

The activities included:

-   Created a project folder named `javascript-experiment-lab`.
-   Created and worked with `index.html`, `style.css`, `script.js` and
    `README.md` using Visual Studio Code.
-   Designed an HTML form to enter a student's name, subject and mark.
-   Used JavaScript to create student objects and store them in an
    array.
-   Displayed student records dynamically in an HTML table.
-   Implemented searching by student name or subject.
-   Added a Delete button for each student record.
-   Calculated the total number of students, average marks and highest
    mark.
-   Added a JSON export feature to download student records as
    `students.json`.
-   Added a JSON import feature to read and restore records from a
    selected file.
-   Added validation to reject invalid JSON structures and invalid
    student records.
-   Added a Reset Sample Data feature for testing and demonstration.
-   Improved the webpage's appearance by writing CSS for the form,
    buttons, statistics and table.
-   Uploaded the project files to GitHub and configured GitHub Pages.

The application was developed without a database, backend server,
Node.js or external JavaScript libraries. Student records are held in a
JavaScript array while the page is running. JSON export and import are
used as a manual backup and restore method.

## 3. Problems I faced and how I solved them

### Problem 1: Understanding the purpose of the JavaScript file

**Actual issue faced:** This was my first practical work with
JavaScript. Initially, I did not understand what a separate `.js` file
was, why it was needed or how it worked with the HTML file.

**How I solved it:** I learned the different responsibilities of HTML,
CSS and JavaScript. I then connected `script.js` to `index.html` using
the script element and tested the webpage in the browser.

### Problem 2: Search functionality did not work correctly

**Actual issue faced:** The student search feature did not initially
display the expected matching records.

**How I solved it:** I checked the search event listener and the
`displayStudents()` logic. I corrected the search and display code and
tested it with different student names and subjects. I confirmed that
searching worked with uppercase and lowercase text.

### Problem 3: Student statistics were not updating

**Actual issue faced:** The statistics section appeared in the webpage,
but the values remained zero even when student records were displayed.

**How I solved it:** I learned that adding HTML elements only creates
places to display values; JavaScript must perform the calculations. I
added a `calculateStatistics()` function and connected it to the record
display process. I tested the function using sample student marks and
verified the total, average and highest mark.

### Problem 4: All JavaScript functionality stopped working after updating the files

**Actual issue faced:** After replacing the project code with the
updated version, the Add, Search, Delete, Import and Export functions
stopped working.

**How I solved it:** I shared the current HTML and JavaScript files for
inspection. The issue was an extra backslash (`\`) at the beginning of
`script.js`, which caused a JavaScript syntax error. I removed the extra
character, saved the file and refreshed the webpage. All the functions
started working again.

### Problem 5: Validating imported JSON files

**Actual issue faced:** I needed to make sure that the application did
not accept files containing an incorrect JSON structure or invalid
student details.

**How I solved it:** I added checks to confirm that the imported JSON
contained an array and that each student record had a non-empty name, a
non-empty subject and a valid numeric mark between 0 and 100. I tested
an invalid JSON object and confirmed that the application rejected it
with an error message. I also exported and re-imported a valid file to
confirm that records could be restored.

### Problem 6: Finding the published GitHub Pages link

**Actual issue faced:** After selecting GitHub Pages as the deployment
source, I could not find the published website link. The branch was
initially set to `None`.

**How I solved it:** I selected the `main` branch and the `/(root)`
folder in the Pages settings and saved the configuration. GitHub then
started building the website.

## 4. Questions I still have

-   How can student records be stored automatically between browser
    sessions without using a traditional database?
-   What is the difference between storing data in a JavaScript array, a
    JSON file and browser local storage?
-   How can I improve the validation of imported files to handle
    duplicate IDs and duplicate student records?
-   How can JavaScript applications be organised into separate modules
    as the project becomes larger?
-   How do asynchronous JavaScript operations work in more detail?
-   How can I write automated tests for JavaScript functions?
-   How can I update the deployed GitHub Pages website whenever I make
    changes to the project?

## Reflection

This experiment was my first practical experience of using JavaScript to
build an interactive web application. At the beginning, I found it
difficult to understand how a JavaScript file worked with HTML and how
functions and event listeners controlled webpage behaviour. By
implementing the features step by step, I gained a better understanding
of variables, arrays, objects, functions, DOM manipulation and event
handling.

The most useful part of the experiment was implementing JSON import and
export. I understood how structured data can be converted into a file,
read back into an application and validated without using a database.
Debugging the issue caused by the extra backslash also taught me that a
small syntax error can prevent an entire JavaScript file from running.

Finally, publishing the project using GitHub Pages helped me understand
the basic process of hosting a static website. Overall, this experiment
improved my confidence in writing JavaScript and gave me practical
experience in developing, testing, debugging and deploying a small web
application.

## Link

-   **GitHub repository:**
    https://github.com/siyanumra/javascript-experiment-lab
-   **Live website:**
    https://siyanumra.github.io/javascript-experiment-lab/
-  
