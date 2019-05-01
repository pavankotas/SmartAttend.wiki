# Feedback received on April 2nd
1.	What if user have no phone to scan
2.	Security challenges as we are getting user mobile config file.
3.	**Question:** Why can’t Student come with QR code and instructor can scan students QR code. 
**Answer:** It not user friendly, as instructor will get interrupted each time when student comes into class as students can also come later the class start. Moreover, if many instructors are using our application all the instructor should have their own device to scan so it not cost-effective solution.
4.	 We are generating new unique QR code for each scan so that Student cannot generate QR code any other means and scan the attendance from any location. 
* **Question:** Do Instructor always need to generate QR code manually for each student. 
 **Answer:** No, Instructor has to generate QR code only once the starting of class later our system will generate new code for each scan.
5.	**Question:** Why are we generating new code for each scan we can send location details to server to identified whether student is scanning from outside or in class.
**Answer:** What if student get the QR code details and generated QR code using some online application and scan the same from outside the scan (next to door in the same building). So having location details cannot stop student cheating.
6.	**Question:** What if student scan from his account and logout and login with his friends account and scan
**Answer:** As student will be in front of instructor they will not have that much time to logout and login but then this is good input we can think of this scenarios and get with the solution, because student can cheat if instructor is not in front.
7.	Try to give live application by April 9th so that we can get enough time to fix bugs if users found any and to incorporate feedback.
8.	Should document the below details:
* Challenges and all the resolution
* Implementation level flow
* Brief about all the technologies used and also  explored and why we chosen the specific.
* System Architecture

# Feedback received on Canvas
1. **Question:** Are you also taking measures like the time limit for the activations of barcode? example - the bar code being active only for the particular class so that late attendance for the class can be avoided.
**Answer:** Thank you Samhitha for your feedback .We haven’t  planned for late attendance But definetly it’s a good feature to incorporate we will plan this in future once we are done with the initial version.

2. **Question:** let's assume that the last student in the class scanned the barcode, after that a new barcode will be generated and he sends that barcode to his friend who is absent since the second student is not in the class and he has access to the barcode. How are you going to handle that in your app?
**Answer:** Thats a deep observation. Yes, we have listed the scenario of last student sending the barcode to his friend. To be frank we don’t have exact solution to the problem.
However, the solution that we thought of was to send the location from the student device and match it with professor device distance. But, on the otherside no one would like to be tracked.

3. **Question:** _Stats that to be provided for Instructor:_
1) providing number of students attended the class. ( which was already mentioned in the PPT)
2) providing each student's percentage of attendance in sorted order for particular course. 
_Stats for the student:_
1) providing the percentage of attendance for each course.
2) Average late arrival time for the class. 
**Answer:** Yeah, we will add the internal architecture of the system in a detailed way in the presentation.
The statistics part that you are talking about, we will definitely consider that. We have them in bucket list too. Good suggestions though.

4. **Question:** You are working on great project. But I feel like there are some complications in this like
1. We can see many late comers to the class which will interrupt the class.
2. If we have any network issue it wastes the class time.
**Answer:**The network issue might not to be considered here as UMKC has free internet service across the campus with which the app will be able to send the necessary details.
But, the late comers issue is still persists. We don’t have any plan to track the time the student sits in the class for now. We will add to this to the backlog and start considering this when users needed this.Overall, it is a crip but great observation.

5. **Question:** The topic you guys have taken was really interesting and I want to know  whether you guys will be able to calculate the percentage of attendance per student like over a month or a semester? Will you be able to generate the bar code that can instantly allow us to know our percentage till date.
**Answer:** Yes the student can view the attendance records based on month, year and with few other categories in this dahsboard.There is no barcode based dashboard that we are thinking of now. You can just login to the application and see the reports.

6. **Question:** Your project eases the work of the professor. Could you please explain how is the bar code generated internally. Also, when is the attendance updated to the database like is it done immediately or after a while.
**Answer:** Barcode is generated using the random function. Yes, the attendance will be marked immediately to the student and professor device will update the barcode immediately.

7. **Question:** I understand how critical is to build the robust application, so the genius students cannot find the loopholes. As we are passing through our student life, we are always interested to find the short path to succeed. Since its routine work for the Professor he/she cannot always enforce strictness to follow some rules based on the application. As of now I can think that, I can easily click an image of QR Code that is generated in the class sitting in the remote place shared by some our classmates or just by sharing my credential to my friend who is sitting in the class to proxy my presence. My simple suggestions to this challenges are as follows,
Make your application robust by enforcing application runs only on authenticated devices. ( eg., by verifying the student phone number by pushing OTP and verifying the same in the application automatically )
Instead of scanning using camera to verify the presence of the student, how about using Bluetooth or NFC or private hotspot by the professor to activate the class attendance.
I tried my best effort to put ideas in this post, hope you people take it as challenge if it makes sense. All the very best ! and eager to see more elements are added to application to make it more robust.

**Answer:** This is one of the best suggestions we had. Thanks for your time and suggestion.
We are not aware of the technological stack that you are talking about we will definitely consider that and try to see if that can be embedded to your project. 
The OTP based authentication is something that we thought of. But, we wanted to keep this app independent of the mobile number. This authentication will be an add on to the security. We will surely consider that once we go live and users start using it.
 

# Feedback received on April 23rd
1. Able to take attendance multiple times which displays duplicate dates in the student report.
2. Obviously the multiple check-in bug can be fixed by checking if the student already signed into that class that day before marking them as attending the class a second time.There should be a loading symbol when the app is logging in as well. You can probably just put "please wait..." below the input fields when you press login. It just looks better if it's obvious the app is logging in.
3. Requested for change password option.
4. Can it be integrated with Canvas. 