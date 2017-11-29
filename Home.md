Welcome to the button wiki!

## How We Address NFRs
The given NFRs our team is highlighting is as follows:
1. The system shall quickly and consistently update the total point count of a user, syncing incremented points with our database.  
2. The system shall use SHA encryption to encrypt each user’s username/password for the security of our user’s data. 
3. The system shall be web-based in order to be compatible with many platforms. This makes our game portable because any application can simply display the game’s webpage’s inside of an application wrapper.
4. The system shall support at least 5000 users at a time.
5. The system shall use icons as wordless prompts to the user so that it is accessible to all users regardless of language or literacy level.

We address each in the following ways:
1. We use an asynchronous update to keep our database and the user's system in sync as the user clicks the button and increments their points. 
2. We use cryptographic libraries to securely generate keys and sign and verify user data.
3. We developed our game specifically to run as a web-based app.
4. We use an asynchronous update with our server so that many users can interact with the game at once without overloading our server or causing backlog.
5. We rely heavily on GUI interface, using symbols instead of text or audible or visual cues and animations to entertain or inform the user.

***

## Class Diagram
![](https://image.ibb.co/d9DGDR/Button_Class_Diagram.png)

***

## Activity Diagrams

![](http://image.ibb.co/nxEHL6/Screen_Shot_2017_11_28_at_10_06_43_AM.png)

![](https://scontent-sjc2-1.xx.fbcdn.net/v/t35.0-12/24209118_2020554387954557_1429581278_o.jpg?oh=8d6ea05df3c0233c310fe3bdb9ba83a7&oe=5A208E29)

***

## State Diagrams
### Bug Report State Diagram
![](https://image.ibb.co/d4dQ9b/statediagram2.png)
### Button State Diagram
![](https://image.ibb.co/gbc1DR/Button_SD2.png)

***

## Deployment/Component Diagram
![](http://image.ibb.co/iiCkq6/24169475_2020555011287828_274803523_o.png)

***

## Proposed Architectural Design
![](http://image.ibb.co/b0drV6/export_1.jpg)
