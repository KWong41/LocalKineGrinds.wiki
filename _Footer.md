Kevin Wong, Ryota Seki, John Bigornia, Calvan Liang
Professor Endicott-Popovsky
ICS 427 Assignment 1
01 January 2021
Assignment 1 Report
. INTRODUCTION
Team Name
Team: Local Kine Grinds 
Team Member List
Kevin Wong, Ryota Seki, John Bigornia, Calvan Liang
Application Title, Description and Functional Requirements Specification
Keep the functionality simple i.e. limit the scope since project time is limited.
The web application will involve a simple login and password functionality in ReactJS (basically Javascript and HTML in one language).  This will entail usernames and passwords that do not share PII (Personally Identifiable Information).  Eventually when everything is finalized, this project should be built like Fort Knox (impossible to penetrate).
Type of program e.g. Browser Extension, Web Application, ..etc
Web Application with a security extension in ReactJS and Node.js.  Possibly able to be used for browsers too
Development Tools
At this stage the only tools documented will be the selected development language and possibly an IDE but no other tools. You will add more tools in this section as we go.
IntelliJ Professional edition, Github, Command Line/Terminal, Computer/Laptop, Javascript, HTML/CSS, React, Semantic UI, Node.JS
B. REQUIREMENTS
Security and Privacy Requirements: 
Establish and define your security and privacy requirements for your program.
Security and Privacy requirements for our program policy is as follows.  Initially, we will begin by creating a simple username and password interface that lets you log-in to the project which gives limited access to the project’s client-based functionalities.  This will eventually need to be upgraded from a username and password authentication to a token authentication for higher security.  These levels of security will be dependent on the roles and responsibilities of what the user is “authorized” to do.  For example, an systems administrator for this program should be able to have full access for the program whereas a project manager for this program should be able to have limited access for this program.  This also refers to as confidentiality, availability, and integrity of a program/project that involves a security policy.
Privacy will be as follows.  Each user containing information or PII (personally identifiable information) should be restricted to his/her own data.  Like any social-media account, the user should be able to access data that he/she can see.  Having said that, the system administrator must also keep this data information from leaking to other people unless authorized to do so (by permission to the user).
Also, come up with a system of keeping track of security flaws that may arise throughout the development process. Describe this plan/system in your report. 
Possible security flaws:  Data leaks/breaches, Trojan Takeovers, individual phishing attempts, identity theft, SQL injections, token authentication takeovers, vulnerabilities exploited by depreciated/out-of-date packages.
How to keep track of this flaw:  By monitoring and maintaining quality assurance across the entirety of the project.  Documentation will be necessary through the use of a XML spreadsheet to log successful and failed attempts of hacking methods to ensure a safe and secure network environment.  Please refer to later documentation of this report for a more in-depth description of this XML spreadsheet. For keeping packages up to date, we will be using Dependabot, which is an automated script that notifies us if a package used in the application is out of date.
Quality Gates (or Bug Bars):
Define levels of security and privacy for your program.
Here are some samples:privacy, security. Your security gates/bug bars do not have to be as complex, but you should choose which situations would apply to your program.
		In the security and privacy requirements section, this is how we may be able to implement our ideas from a requirement to specify a working function for our project.
		Level 0 - No Security.  Public access.  
No use of sensitive information or PII data accessible anywhere
Level 1 - Lowest Security, any joe-schmoe can access this data, public access.
No use of sensitive data but possible access to PII
Level 2 - Mid Security, anyone that has access to an authenticated username and password may access this data, user/client access.
Only sensitive data relevant to the user/client only
Level 3 - High Security, anyone that has authenticated access requiring token authentication and a username and password may access this data, Administrative access.
Nearly full user access of sensitive data
Level 4 - Critical Security, highest level access authentication.  Administrative and Client/user based access.
Full user access of sensitive information and PII data.  100% user privileges.
Highest security level.  The “fort knox” of security.  Nearly impenetrable.
Editor access.  Able to change user data information or PII information levels to avoid fraud
Risk Assessment Plan for Security and Privacy:
Determine how you will assess security and privacy and which parts of your program need threat modeling and security reviews. Here is a template example.
By developing a risk assessment task oriented template to see if the project is doing what it’s supposed to be doing without the risk of damage from vulnerabilities.  For example, if you are uploading a file, ensure that this file is not able to generate an attack from a hacker.
Security review will be conducted in the event the project is compromised due to vulnerabilities or other outsider threats
https://docs.google.com/spreadsheets/d/1120eU6o1NT_tKWytwXOKIMFdsSlSDFUXxZL7NdkrWqg/edit?usp=sharing
C. DESIGN
Design Requirements: 
Decide on a set of design requirements. Look back to the privacy and security requirements in section B part 1 as well as the functionality described in section A part 3. What design features should you implement to make sure that you meet those functional and security requirements as specified?
We would need to implement a login/password functionality in this project.  Then we would have to build upon this functionality by enabling different types of levels of access for each role.  Administrators get full access, clients get limited access, and managers get mid to full access for example.  Each role will have it’s own private data (PII) to use.  By also implementing a REST API type of interface in Javascript/HTML/CSS (React), we can achieve these functional and security requirements as specified above.  This REST API will also include a security token authenticator as well that expires within a certain amount of time.  This REST API will communicate to the user as well as the local or remote server through the use of data propositions.  The user requests data and the REST API will return the data provided for the user or client based on what role this user has access to.  Once all of this is established/implemented, we will be able to test the functionality of this project by using our Risk Assessment form to see what fails and what succeeds and adjust accordingly.
Steps are as follows:
Implement a login/password function in ReactJS
Add in token authentication for each role
Specify different roles of functionality per user
Implement what we need to do in terms of project management and functionality (what this project is doing with these security measures)
Test each occurrence of login and password for each role using the Risk Assessment form
Attack Surface Analysis and Reduction:
Determine privilege levels for your users and perform an attack surface analysis.
The privilege levels being determined will be based on what each user will need to keep the project functioning at no risk of a data breach or vulnerability.  
An attack surface analysis is basically an evaluation or test to find out which parts of the system need to be tested to keep the project secure and free from vulnerabilities.  I believe the Risk Assessment report will do just fine to maintain security and lower vulnerabilities for our current project.
Since this is the first version of your program, compile a list of vulnerabilities from a similar program that could apply to yours. Using a similar program as a vulnerability reference will give you an idea of how your program may be vulnerable. Consider the ways a malicious user may attempt to exploit the code or other aspects of the program.
List of vulnerabilities that could apply to our program:
 Buffer Overflow
SQL Injection (if and when we use a database implementation)
Forgery of a username and password (phishing takeovers) using an email or simply stolen data or credentials.
REST API data breach attempts (basically, by writing functioning code in the URL bar as input, you can get projects to output data in relation to whatever the REST API is using as JSON data or database data
Threat Modeling: 
Create a threat model for your program.
You may use the SDL threat modeling tool, but you are not required to.
Your threat model should contain a graphic representation of all the information in your program and how it is all connected (a data flow diagram (DFD)).
Add privilege boundaries to your diagram and categorize your possible threats.
If the above guidelines for this section should feel confusing, i.e. regarding what is deliverable, just complete steps 1 and 3 here.
Threat Model for Project:  Local Kine Grinds
https://drive.google.com/file/d/1B8A06_rEazYsbvt2x0UIfK1rKjRunnzL/view?usp=sharing

C. IMPLEMENTATION
Approved tools: 
Compiler/ Tool
Minimum Required Version and Switches/Options
Optimal/ Recommended Version and Switches/Options
Comments
Meteor
Meteor Application 1.12
 Meteor Application 1.12 or higher recommended
 
Semantic UI React
Version 2.0.3
 
Recommended Version:  2.0.3 or higher
 
 
CSS
Version 2.0.3 built into Semantic UI React
Recommended Version 2021
 
Uniforms
Version 14.00.50727.42 Use /GS
 
 
 
 
ESLint
Version 1.4 2015 release
 
 Used for static analysis
IntelliJ Professional Edition
Version 203.7148.40 2021 build recommended
 
2021 build or current version recommended
 Visual Studio Code or Eclipse also an option
 
Node.JS
Version 12.18.4 release
 
 
 
Deprecated/Unsafe Functions :
 
Compiler/ Tool
Minimum Required Version and Switches/Options
Optimal/ Recommended Version and Switches/Options
Comments
Meteor
Meteor Application 0.02
 Meteor Application 1.12 or higher recommended
https://snyk.io/test/npm/meteor
 
 
Semantic UI React
Version 0.56.11
AND
Version 0.56.6
https://snyk.io/vuln/npm:semantic-ui-react
Recommended version 2.3 or higher
 
 
Node.JS
Version 15.7.0 release
https://nodejs.org/api/deprecations.html
Recommended version 12.18.4 release or higher
 DEPRECATED VERSION
 
 
Static Analysis: 
We have chosen ESLint for it’s debugging, spatial, and proprietary services to ensure code compatibility is being run at an organizational level.  
Compiler/ Tool
Minimum Required Version and Switches/Options
Optimal/ Recommended Version and Switches/Options
Comments
ESLint
Version 1.4 2015 release
 
Recommended Version:  2.0.3 or higher
 To run this specifically, type meteor npm run lint
 
 
 
