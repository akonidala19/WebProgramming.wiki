# OBJECTIVE:
The main objective of this ICP is to understand the importance of Angular, explore components in Angular and develop use cases in Angular.

# GitHub Repository
https://github.com/UMKC-APL-WebMobileProgramming/ICP5-akonidala19

# IMPLEMENTATION:
Question 1: Countdown Timer.
In this task we will have to develop a basic countdown timer application using Angular elements.

## CODE

Here, I created the new component for timer task by running the command ng generate component componentname in the terminal window.

### HTML

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/1.png)


### TYPE SCRIPT

In angular we dont have javascript instead we have typescript for this task I have written as shown in the below snippet
where it defines to enter time and date of the event.

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/2.png)

In the below snippet it has onclicksubmit function where, the timer gets start on clicking on the button submit.

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/3.png)

In the lesson plan as it was mentioned, if possible, combine both the To-do and Countdown Timer in a single application.
So the below code is for TODOLIST html code which I have written in todo.component.html
Where it has the list, where we enter the todo tasks

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/4.png)

### TYPESCRIPT 

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/5.png)

As we have to display both the components in a page, I have tagged both the component names in the app.module.ts which is the parent ts file.

![](https://github.com/akonidala19/WebProgramming/blob/main/ICP5/screenshots/7.png)

### OUTPUT

The page contains both the timer and the todo task, as I have tagged both the components in single page.

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/6.png)

If we click on the calendar it will display the calendar and we can select the day and date from which day the timer should start.

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/7.png)

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/8.png)

In order to add a task enter the task in the input box and click on the add item button, so the task will get created.

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/9.png)

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/10.png)

By clicking on the delete button the task it will get deleted.

![](https://github.com/akonidala19/WebProgramming/blob/main/icp5/screenshots/11.png)

## VIDEO LINK

https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=90a8650f-ee1c-4288-ba7e-ade80042d1ba

