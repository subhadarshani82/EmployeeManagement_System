# Employee Management System Task for Arosys Technologies

## Project Overview

The **Employee Management System** is a web-based application developed as an interview task. It allows users to manage employee records efficiently with features such as adding, viewing, updating, deleting, and searching employees. The system ensures data validation and provides user feedback through success and error messages.

## Project Description
Employee_Management_System 
A web application to manage employees with features like:
- Add, Read, Update, Delete (CRUD) employees.
- Search employees by name, email, or contact.
- Validation on blank or invalid entries.
- Shows success/error messages in modals.

  ## Features

- **Add Employee:** Create new employee records.
- **View Employees:** List all employees in a tabular format.
- **Update Employee:** Edit existing employee details.
- **Delete Employee:** Remove employee records.
- **Search:** Find employees by name, email, or contact number.

## Technology usage
python 3.11.5
django 5.2.5
html,css,bootstrap 5
mysql


## steps to Installation
1. Clone the repository:
git clone https://github.com/subhadarshani82/EmployeeManagement_System.git

2. Navigate to the project folder:
cd employee_Management_System

3. Create and activate a virtual environment:
#windows
virtualenv venv
venv\Scripts\activate

4. Install dependencies:
pip install -r requirements.txt

5. Apply migrations:
python manage.py migrate

Ensure MySQL is running.
Update database credentials in employee_management_system/settings.py if needed.

7. Run the development server:
python manage.py runserver


8. Open the app in your browser:
http://127.0.0.1:8000/

## Usage
Click "Add New Employee" to add an employee.
Use "Update" button to modify employee details.
Use "Delete" button to remove an employee.
Use the search bar to search employees by name, email, or contact.
Use "Home" button to return in main employee list page.
Form validation ensures entries are correct, with messages shown in modals.



### 🚀 Possible Improvements

While implementing the project, I followed the given design closely.  
(For example, I added an **"All Employees"** button which was not in the original design.)  

There are still several areas where the application can be improved further.  
Some quick ideas that came to mind are listed below:

#### UI Improvements
- We can add **pagination** for the employee list to handle large datasets smoothly. 
- Highlight the **row being edited or updated** for better user feedback.
- we can add **loading indicators** for CRUD actions to improve the UX. 
- The button color should change as per intended like(Delete should be in red)
- Currently backend validation is implemented; we can also add **UI validation with inline error display** for a better experience.

#### Backend Improvements
- we can add **unit tests** for views and model logic to ensure reliability. 
- Implement **authentication and role-based permissions** for different types of users for an realtime projcet.