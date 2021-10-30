# Web_Lesson9: Developing an application using Android Studio

### Name: Ashwini Reddy Konidala
### ICP Group number: 3

# Github repository Link:
https://github.com/UMKC-APL-WebMobileProgramming/ICP9-akonidala19

# Partner Details

### Name : Rishmitha Chennupati

# Partner's Github repository Link:
https://github.com/UMKC-APL-WebMobileProgramming/ICP9-RishmithaChennupati

# Source Code:
https://github.com/UMKC-APL-WebMobileProgramming/ICP9-akonidala19/tree/main/ICP9/Source

# Task 1

Create an application (Pizza Ordering App)

Create an order page with checked boxes

User can choose different types of toppings

Summary button will navigate user to order summary page

Order button on both screens will send summary to email.

# Screenshots

The Mainactivity.java page has a method where it has a search button on clicking on that it should navigate to the orderactivity page.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/1.png)

In the mainactivity.xml page I have drag and dropped a plaintext and button elements.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/2.png)

So, in the below orderactivity page the code defines that we have defined the prices for the toppings and in the oncreate function we are getting the values which were checked.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/3.png)

The below code snippet explains to check the validation whether the user entered his/her name and the getdetails method explain we will get all the details what ever the user selects. And the order summary method explains the list or orders we placed.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/4.png)

The below code explains what should happen when a user clicks on the order button and also how it is calculating the number of orders.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/5.png)

This explains how does increment and decrement functions actually works, if we keep on decrementing and the values becomes zero then it will toast a message saying "please select atleast one pizza". And also if the user keep incrementing and when it reaches 20 the it will display a quote saying "Please select less than 20 pizzas".

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/6.png)

The below screenshot explains what are the elements we dragged in the orderactivity.xml

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/8.png)

There is a button called summary onclicking that it should navigate to the summaryactivity.java 

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/9.png)

In the summaryactivity.xml page I have dragged a button and plain texts.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/10.png)

In the androidmanifest page I have modified it as below inorder to display the icon for the application.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/11.png)

# OUTPUT

It shows the application with the icon we gave along with all the applications in the phone.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/12.png) 

On clicking on that application it will navigate to the below page where it has a button called search

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/13.png)

On clicking on the search button it displays the below page

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/14.png)

In this page the user has to enter his name and also select different toppings and also the size of the pizza.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/15.png)

After selecting all the required items and then clicking on the summary button, it will display a page as below showing the items we selected

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/16.png)

If if click on the go to order button it should navigate back to the order page.


In the order page we have button called order, on clicking on that button it should send an email to the user where it navigates to the gmail with the given email user and with the subject ordersummary.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP9/ICP9/screenshots/17.png)


# VideoLink:

https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=5cbf80d8-7aa9-4f41-adb4-add1002053dd
