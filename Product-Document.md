## Welcome to the Force-Request-ChiUSDE wiki!
### This is a User Guide for the Force Request System. The purpose of this page is to document the current features in the Force Request System and provide a guide to new users.


## This is the landing page for Students and Admin to login. Admin will have to give in their pre-assigned username and Password to login, students can create new account by signing up. 

![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/26b23f64b19bd50441eff3def27bd7b4b28c9bb5/documentation/Screenshots/landing_page.jpg)

# ADMIN DASHBOARD
### The dashboard gives a snapshot view of all the requests that are consolidated in the admin's account.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_dashboard.jpg)<br/>

## 1. Viewing Requests
### Upon logging in as Admin, the Dashboard is populated with all the requests. Each Request from a student is polled under the Course number. By expanding each course, admin will be able to see the requests populated under each of them.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_Req_exp.jpg)

## 2. Filtered View
### The admin can filter the requests from either the semester view, or the State view. This will either hide/unhide each of the requests in all the courses, for easier view. The list can also be sorted by clicking against each of the titles in the grey Row. 
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_filters.jpg)

## 3. Student Details
### Clicking on any student name, will show the details of the student and the Force Requests made by the student. The admin can choose to "Hold" any of the Requests right from this window, if they see any conflicting requests. 
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_studentname.jpg)

## 4. Request Details
### Clicking on Details next to any request will show all details related to the Request, including Student Details, Notes by student, previous admin notes and the admin priority assigned. If any student is marked as Unverified, it means the details provided by them during sign up did not match the entry in TAMU directory. 
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_details.jpg)

**4.1. Admin Notes:** The admin can add new notes regarding the request in this page.

**4.2. Admin Priority:** The Priority can be changed for each request. The requests in the dashboard will be sorted based on the admin priority, with highest priority, coming on top for each course. 
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_priority.jpg)

**4.3 Logs:** Clicking on Logs will show the timeline of the Request, with the latest change coming on the top.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_logs.jpg)

## 5. Change Request State
### The State of the Request can be changed by selecting each request using the Radio button. Multiple requests can be edited at the same time. The drop down at Select state will help the admin move the request to any of the states. The admin can also email each of the Students for any clarification by clicking the "Email Selected link".
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_change_state.jpg)

## 6. Request Confirmation and Email Notification
### Once the state is selected and the admin clicks on the Update Selected button, the page will move to a compose message view. Most of the details are taken from the Email Template. The tags within < > are going to be populated from information on the previous page.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_compose.jpg)
### If "Confirm" is clicked, there will be an email notification to the student on the status update. If "Confirm without notification" is selected, there will be no email sent to the student. The status on Dashboard will update, if and only if either of these confirm buttons are clicked. 
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_statusupdate.jpg)

### Email For Status Update looks like this, with Tags replaced.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/status_update_email.jpg)

# More Actions from Admin
### Upon Clicking More Actions in the Admin Dashboard, the admin will be able to perform lot more actions in the system such as, adding another admin, registering a student, creating force request on behalf of student, set Limits, etc. Each of the actions are explained below in detail.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_more_act.jpg)

## 1. Add New Force Admin
### Upon clicking Add New Force Admin, the page goes to a form view. This requires filling of the UIN, Email and a password to allow a new admin.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_new.jpg)

## 2. Add New Student
### Upon clicking Add New Student, the page goes to a form view. This requires filling of the UIN, Email, Major, classification and a password for registering a new student on the Force Request System.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_new_student.jpg)

## 3. Add New Force Request
### Upon clicking Add New Force Request, the page goes to a form view. This feature will allow the Admin to create a Force Request for a student. This requires filling of the UIN, Graduation Date, Course and Section details.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_new_FR.jpg)

## 4. Set Force Request Limit
### Upon clicking Set Force Request Limit, the page goes to a form view. This feature will allow the Admin to set a limit for each Classification of students, the number of requests that can come for a course based on priority. 
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_limitFR.jpg)


## 5. Edit Email Template
### Upon clicking Edit Email Template, the page goes to a editable text box. This feature will allow the Admin to set an email template. This is useful to change, if they have to send bulk messages, without having to edit for each email.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/admin_EmailTempl.jpg)


# STUDENT SIGNUP
### A student can signup onto the Force Request system by clicking the Sign up on the landing page of the application. This will direct them to a form, which requires name, UIN, major and password. The details here should match with the entry in TAMU directory. If there is a mismatch, the student will be marked as Unverified in the admin view.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/stu_signup.jpg)

### The Student will receive an email with a URL confirmation. Once they click on this URL, it will redirect them to the landing page and confirm their registration. The student can now login to the Force Request System.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/stu_reg_conf.jpg)


# STUDENT DASHBOARD
### Once a student logs in, their Dashboard will show all their previous requests and their state. They can create a new request or update their profile from here.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/stu_dashboard.jpg)

## 1. New Force Request
### Once student wants to create a new request, the form page is already populated with Data from his signup. He will need to update the course number, section and any notes for the Admin that they wish to convey. This request will appear in the admin page, and their dashboard will be updated too. They will get an email confirmation for this request. 
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/stu_newreq.jpg)

## 2. Edit or Delete Force Request
### The student can change their priority of request or Delete it back from their dashboard. This can be done only before their request moves to an approved state.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/stu_edit.jpg)

## 3. View Your Profile
### The student can update any details by clicking the View Profile and change any details therein.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/stu_update.jpg)

## 4. Change Your Password
### Old Password can be replaced by a new password for logging onto the Force Request Application.
![](https://github.com/khalednakhleh/Force-Request-ChiUSDE/blob/master/documentation/Screenshots/stu_changepwd.jpg)

***
