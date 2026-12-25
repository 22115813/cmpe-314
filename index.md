Project Number: 1
Title: fall semster
Class Group 1
Team Members
Description
# FitTrack

**Project Number:** 1  
**Class Group:** 1

## Team Members
- Tawfig Malik (22115813): [GitHub profile](https://github.com/22115813)

## Project Description
FitTrack is a browser-based app for tracking workouts and viewing fitness progress.

## Lab 1: Gantt Chart
![Lab 1 Gantt chart](gantt-lab1.png)

This chart shows a sample software project from 28 December 2026 to 25 February 2027, in working days. The critical path is shown in red.

## Lab 2: Resource Allocation
![Lab 2 Gantt chart](gantt-lab2%20(1).png)

Alex (Project Manager) handles requirements and use cases and supports user acceptance testing. Jamie (Backend) does the architecture and backend, and Taylor (Frontend) does the UI and frontend; both share API integration and bug fixing. Morgan (QA) handles testing and documentation. Casey (DevOps) does setup, database design and deployment. Database design went to Casey because Jamie was busy with architecture at the same time.

## Project Plan: FitTrack
![FitTrack Gantt chart](gantt-project.png)

The plan runs for 40 working days, from 28 December 2026 to 19 February 2027. I am the only team member, so the tasks run one after another. Assumptions: work is Monday to Friday, holidays are not counted, and data is stored in the browser.

## Lab 3: Use Case Diagrams

### Online Bookstore
![Bookstore use case diagram](usecase-bookstore.png)

**Actors**
- Customer: searches and views books.
- Registered Customer: a type of Customer who can buy books.
- Administrator: manages books and orders.
- Payment Gateway: external system that processes payments.
- Email System: external system that sends emails.

**Use cases**
- Search Books: find books in the store.
- Search by Title / Author / Genre: specific ways to search.
- View Book Details: see price, description and reviews.
- Log In: access a registered account.
- Add to Cart: save a book to buy.
- Place Order: check out with shipping and payment information.
- Process Payment: charge the customer through the gateway.
- Send Order Confirmation: email the customer after payment.
- Add Book / Update Book / Remove Book: manage the inventory.
- Update Order Status: mark orders as shipped or delivered.
- Notify Status Change: tell the customer the status changed.

### FitTrack
![FitTrack use case diagram](usecase-fittrack.png)

**Actor**
- User: a person tracking their fitness.

**Use cases**
- Log Workout: record a new workout.
- Validate Input: check the entered data is correct.
- View Workout History: see past workouts.
- Edit Workout: change a saved entry.
- Delete Workout: remove a saved entry.
- View Progress Charts: see progress as graphs.
- Set Fitness Goal: save a target to work toward.
