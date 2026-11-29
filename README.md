# Ex02 Time Table
## Date:29/11/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Document</title>
</head>
<body><center>
    <h1>
        SCHEDULE OF SEC SEM 1
    </h1>
    <table border="10" style="text-align: center; width: 90%;height: 90%;background-color: aqua; ">
        <tr>
            <th>
                DAYS
            </th>
            <th>
                8:00 - 9:30
            </th>
            <th>
                9:45 - 11:15
            </th>
            <th>
                11:30 - 12:15
            </th>
            <th>
                1:15 - 2:45
            </th>
            <th>
                3:00 - 4:30
            </th>
        </tr>
        <tr>
            <td>
                MONDAY
            </td>
            <td>
                PYTHON
            </td>
            <td>
                BEEE
            </td>
            <td>
                MENTOR MEET
            </td>
            <td>
                WEB
            </td>
            <td>
                EDM
            </td>
        </tr>
        <tr>
            <td>
                TUESDAY
            </td>
            <td>
                PYTHON
            </td>
            <td>
                CALCULUS
            </td>
            <td>
               ---
            </td>
            <td>
                CALCULUS
            </td>
            <td>
                COMMUNICATIVE ENGLISH
            </td>
        </tr>
        <tr>
            <td>
                WEDNESDAY
            </td>
            <td>
                PYTHON
            </td>
            <td>
                ---
            </td>
            <td>
                MENTOR MEET
            </td>
            <td>
                ---
            </td>
            <td>
                CDS
            </td>
        </tr>
        <tr>
            <td>
                THURSDAY
            </td>
            <td>
                ---
            </td>
            <td>
                WEB
            </td>
            <td>
                MENTOR MEET
            </td>
            <td>
                COMMUNICATIVE ENGLISH
            </td>
            <td>
                ---
            </td>
        </tr>
        <tr>
            <td>
                FRIDAY
            </td>
            <td>
                CYBER LAW
            </td>
            <td>
                ---
            </td>
            <td>
                MENTOR MEET
            </td>
            <td>
                WEB
            </td>
            <td>
                EDM
            </td>

        </tr>
        <tr>
            <td>
                SATURDAY
            </td>
            <td>
                ---
            </td>
            <td>
                CYBER LAW
            </td>
            <td>
                MENTOR MEET
            </td>
            <td>
                ---
            </td>
            <td>
                ---
            </td>
        </tr>
    </table>
</body></center>
</html>
```
## OUTPUT
<img width="1891" height="948" alt="image" src="https://github.com/user-attachments/assets/81a3f1e4-66da-46d1-9703-7fe4d3cc75f0" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
