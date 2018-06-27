**Use Case 1**
<p> Provide URL to GitHub Wiki with DETAILED Instructions to test a user related to another user </p>
<p> Student to Tutor: From the profile page, click login and then login with a student username and password. You will arrive at a student profile page. Click student dashboard and you will be sent to a tutor search display page. There you can type an address into the search bar. For example. type Boston, MA. Click the Search button and the map will rerender to show you the location you wanted (using gmaps api). It will also then show you a list of potential tutors for you by username at the bottom. Click on a username e.g Bob and you will be directed to a scheduling page. You cannot schedule as a student but you can see this tutor's appointments ad schedule for one by clicking the schedule button. If you go to your profile, you can see your appointments you scheduled for. Alternatively if signed in as a tutor, you can create appointments.</p>

<p> Parent to Student: From the home page, click on login and then login with a parent username and password. You will be at a parent profile page. Click on parent dashboard. To add students to follow, enter a student username and click the plus button. To view that student's scheduled appointments, click on the student in student list on the left and the student appointments will show up on the right. You can also unfollow a student by clicking the x, at which point you won't be able to see that student's appointments. </p>

**Use Case 2**
<p>Provide URL to GitHub Wiki with DETAILED Instructions to test a user searches for list of domain objects that match a criteria </p>
<p> Student searches for tutors by location: in the url mapping to /search users can search by address to render a map of that area. This will then search and display the tutors will locations in the bottom.</p>

**Use Case 3**
<p> Use Case 3 - Provide URL to GitHub Wiki with DETAILED Instructions to test a user views details of a particular domain object listed in the search results </p>
<p> Tutor/student clicks on appointments or subjects: When you are on the profile page of a tutor, you have the capacility to click on the Subjects button and render all the subjects you have available to you. As a student as well, you can also click the appointments button to see what appointments and details of the appointments you have scheduled. </p>

**Use Case 4**
<p> Provide URL to GitHub Wiki with DETAILED Instructions to test a user views all domain objects related to the user, e.g., a critic sees all their movie reviews listed in their profile page, a buyer sees all orders and/or items listed in their profile page, etc </p>
<p> Student/tutor sees all of their appointments on the profile page: Students are capable of seeing all their appointments they scheduled. Tutors on their tutor dashboard/scheduler are able to see all the appointments they created and on their profile they are able to see all the subjects.  </p>

**Use Case 5**
<p> Provide URL to GitHub Wiki with DETAILED Instructions to test a user views all other users related to the user</p>
<p> Tutor and student: When logged in as a student, you can navigate to the student dashboard from the profile page and view all of the tutors available near you. </p>

<p> Parent to student: When logged in as a parent, you can navigate to the parent dashboard from the profile page and view all of the students you follow. </p>

**Use Case 6**
<p> Provide URL to GitHub Wiki with DETAILED Instructions to test a user related to a domain object, e.g., a user bookmarks their favorite book, a user creates a playlist, a buyer buys a product </p>
<p> Tutor creates an subject: On the profile page of a tutor, there is a textbox and a create subject button. The user can type in the title of a subject and click the create subject button to make the subject. Clicking in the Subjects button will have them load for view. </p>

**Use Case 7**
<p> Provide URL to GitHub Wiki with DETAILED Instructions to test a domain object related to another domain object, e.g., add a song to a playlist, an order that contains several products, a recipe that contains several ingredie </p>
<p> Appointment & subject: In the schedular/tutor dashboard that you can get through to tutor profile, you can see the list of appointments created. One of those columns is the subject title associated for that appointment. When you create an appointment you can type in one of the subjects that exist from the profile page (or make a new one in profile). When you click Add Appointment the subject get added to its own sql table and a reference added in the appointment table.  </p>

**Use Case 8**
<p> Provide URL to GitHub Wiki with DETAILED Instructions to test an admin creates a user </p>
<p> From the home page, click on login to navigate to the login page. Login with admin credentials. You will be directed to the profile page. From the profile page, click on User Admin which will direct you do the user admin page where you can edit and add users. To create a user, type in user attributes in the input boxes and press the + button. This will add the new user to the user list and to the database of users.</p>

**Use Case 9**
<p>  Provide URL to GitHub Wiki with DETAILED Instructions to test an admin lists all users </p>
<p> From the home page, click on login to navigate to the login page. Login with admin credentials. You will be directed to the profile page. From the profile page, click on User Admin which will direct you do the user admin page where you can edit and add users. This is a list of all users registered on the website. </p>

**Use Case 10**
<p> Provide URL to GitHub Wiki with DETAILED Instructions to test an admin edits/updates a particular user </p>
<p> From the home page, click on login to navigate to the login page. Login with admin credentials. You will be directed to the profile page. From the profile page, click on User Admin which will direct you do the user admin page where you can edit and add users. To update a user, click on update next to the user that you would like to update. This will populate the input fields above the user list. Change the values of the user that you would like to update and click update. The user values will get updated in the list and in the database.</p>

**Use Case 11**
<p> Provide URL to GitHub Wiki with DETAILED Instructions to test an admin removes a user </p>
<p> From the home page, click on login to navigate to the login page. Login with admin credentials. You will be directed to the profile page. From the profile page, click on User Admin which will direct you do the user admin page where you can edit and add users. To delete a user, click on the x button next to the user in the list that you would like to delete. This will delete the user from the list and the database.</p>