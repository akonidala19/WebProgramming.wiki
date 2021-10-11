# Web_Lesson7: MEAN Stack
## Name: Ashwini Reddy Konidala
## ICP Group number: 3

## Lesson Overview:
In this lesson, we are going to discuss MongoDB, Express.js, NodeJS, and MEAN stack.

## Use Case Description:
Library Management System:
The user can add and view the books from the collection of books in the library.

## Programming elements:
MongoDB, Express.js, Node.jsand MEAN stack

## Github repository Link: 
https://github.com/UMKC-APL-WebMobileProgramming/ICP7-akonidala19

## Source Code:
https://github.com/UMKC-APL-WebMobileProgramming/ICP7-akonidala19/tree/main/ICP-7/Web_Lesson7/LibraryManagementSystem


## Instructions to execute Source Code:
### LibraryManagementSystem

Step1: Start the Mongo Server(Refer Installation PPT)

Step2: Install node modules (command: 'npm install')

Step3: Start node server (command: 'npm run start')

Step4: Navigate to localhost (http://localhost:3000/) to display and interact with the application

## In Class Programming(ICP):
In the above use case, implement update and delete functionality (user should able to update the book details and delete the book from the database)

Note: Change the UI if you are going to use the given code

BASIC SOURCE CODE HAS BEEN GIVEN IN THE CLASS AND APPROPRIATE CHANGES HAVE BEEN MADE

The front-end (User Interface) of this ICP, about Library Management System, running on localhost using Angular. In this, the user has an interface where they can give details for the books. After creating/ entering new book details, they can either edit the book details or can delete it completely.

The below screenshot consists few of the main details of the book and are displayed as a table.

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/1.PNG)

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/2.PNG)

The below is the screenshot of the typescript file of the book component where we are intializing the book component

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/3.PNG)

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/4.PNG)

This is the book.create component. The book-create.component is the part where the user can enter details for the book to be created. The user can only save the details when all the fields are given.

We have used input tags to enter the details

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/5.PNG)

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/6.PNG)

The below is the typescript file for the book.create component

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/9.PNG)

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/10.PNG)

The below is the screenshot for book.detail component. The book-detail component is the part where the user can view the details for the book.

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/11.PNG)

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/12.PNG)

Typescript file for the book.detail component

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/13.PNG)

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/14.PNG)

HTML file for the book.edit component. The book-edit component is the same as the create component where the user can edit the details for the book.
![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/15.PNG)

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/16.PNG)

Typescript file for book.edit component

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/18.PNG)

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/19.PNG)

The index.html file is the main UI page component

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/21.PNG)

## OUTPUT

Below is the screenshot for the mongodb database where there are existing records in the table. Mongodb used here as the Database to store the details given for the book.

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/22.PNG)

The main output of the page, where it has the existing books created in the list. The url we can see is localhost:3000

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/24.PNG)

After clicking on the plus icon button the below page will display where we can enter the details for the book to be created.

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/25.PNG)

If we click on the pen icon button we can edit the details for the book and then we can save it.

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/26.PNG)

The edited record can be seen in the mongodb

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/27.PNG)

After clicking the delete button, the record gets deleted both in the list view and also in the mongodb.

![](https://github.com/RishmithaChennupati/Web-And-Mobile-Programming/blob/main/ICP-7/Web_Lesson7/Documentation/28.PNG)


## Video Link: https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=e18f865d-0f33-4139-b0c1-adbe0052b8de&start=302.501691
