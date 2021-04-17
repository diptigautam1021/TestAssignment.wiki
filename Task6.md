**# NoteApp**

<p>Question1 : what user login and session strategies could be used?</p>
<p>Ans       : Basic authentication HTTP protocol . And session will be managed via Spring Boot Framework.</p>

<p>Question2 : how would your UI solution facilitate extension and reuse?</p>
<p>Ans       : Proposed UI Framework helps to speed the development of front end application. This enables the developers to build beautiful, responsive multi-device application which create a base around which the rest of the project can be built.
UI Solution Consist of:
* Programs that support the main design
* Code libraries
* Tool sets
* Application Programming Interfaces (API)
* Server 
Features:
* compatibility for almost all the browsers.
* customizable as per the designs of your project.
* Cost Effective.
* UserFriendly.</p>


<p>Question3 : what as considered when deciding on a storage component?</p>
<p>Ans       : While deciding the storage component key factors are security, scalability, and cost.</p>

<p>Question4 : how might the capability for a user to share a note publicly affect the design?</p>
<p>Ans       : If User shares the Note Publicly then other user's will be aware of the information need to shared publicly. 
            But to give the user permission to share note publicly we can assign role and allow user to share the information to the assign role based 
            user rather than sharing it to everyone. This functionality will increase the efforts to design the implementation.
            Because if we make the Note public the we can list the notes despite of user But it will display lot more data .then we have implement paging 
            logic to handle thousands of note lines . This will change the design pattern and efforts to implement it. </p>

<p>Question5 : what additional capabilities would be useful, and how would these affect the design</p>
<p>Ans       : Additional capabilities . 
            * Paging to display 'n' numbers of lines. It will change the front view.
            * Roles so that user can share the notes with specific user's having same role Roles and allow them to delete the notes if necessary.It will 
             add extra logic to the application.</p>