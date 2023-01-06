
# 1. Introduction

 ##   1.1. Purpose of the document

The purpose of this Software Design Document is providing the details of project titled as “SoruSor”.

The target audience includes persons who have expertise about a certain topic or who want to receive or provide ideas, as well as students who want to find the correct information.The goal of this website is to provide the questioner with accurate information as quickly as possible, as well as opinions of individuals on subjects that do not need accurate knowledge.

Due to the vast quantity of knowledge that is currently available online, the Web is increasingly becoming a fantastic resource for solutions to a variety of unrelated problems. Users regularly use search engines like Google to locate the information they need online. It is well known that not everyone is equally adept at using Google. Others might not be able to discover information as quickly and precisely as other individuals can. This website makes it possible for the person asking the inquiry to readily acquire the information while also receiving the correct information and views of others on matters that do not call for the correct information. Although there are similar websites for people from other countries, Turkey lacks an accessible and dependable questioning website. Some websites used in Turkey that perform the same goal but have insufficient user interfaces are unable to deliver the required information in a welcoming and expert manner.

The aim of our SoruSor site is to achieve this goal by giving users a user interface that is appealing and functional, utilizing technology that relies heavily on user votes, comprehending the main idea and avoiding elements that contain insults, violence, and offensive attitudes, and providing accurate information resources based on the opinions of experts or opinions on a subject. Users may quickly and efficiently get the appropriate information using this website. While users are receiving this information, it stops them from accessing harmful stuff. Users may utilize and access this project with ease. Users use our website in order to learn the truth about a topic and to learn what other users think about it.

Using the topics you choose, you may search for questions and answers on our website, and the results will appear in your feed. It includes a wide range of subjects, such as physics, mathematics, philosophy, literature, photography, mobile apps, and gastronomy. Users may do interest-based searches and customize their feeds. The website and mobile app have received a ton of really helpful and instructive information from users all around the world. There are some accurate and objective queries. Others draw on personal encounters or want a professional assessment. People share their own, positive and negative, experiences in this field, providing other users an opportunity to comment and get new perspective. In the replies area, there is also a voting mechanism using plus and minus signs. Your answer will get better as you receive more votes. Additionally, SoruSor includes a system that uses machine learning and artificial intelligence to make sure that no offensive or violent remarks or reactions are made. Users are shielded from hazardous information in this way, and it is assured that they won't suffer any negative effects.


##    1.2. Scope of the software

This document contains a complete description of the design of SoruSor.



While using the website, the user is expected to login. The questions and answers you find can then be searched for based on the themes you select, and they will show up in your feed. It covers a variety of topics, including science, arithmetic, philosophy, movies, photography, mobile apps, food, and creative writing. People from all over the world have provided a lot of really useful and instructional content to the website and mobile app. Some of the inquiries are factual, while others call for an expert's judgment or concern one's own experiences. It truly provides you a fresh outlook on a variety of problems. 

Additionally, a plus-and-minus voting mechanism is present here. Your answer will get better as you receive more votes. Users can quickly get the information they need by searching for questions and topics. At the same time, it provides a seamless experience to users by blocking insulting questions, answers and messages using artificial intelligence.



##    1.3. Overview of the software architecture

Consistency in app data is ensured by MongoDB, an open-source document database that was created with scalability and developer inventiveness in mind. MongoDB bridges the gap between rapid and flexible crucial stores and database systems because to its broad range of capabilities. Back-end apps are made using the Node.js JavaScript execution framework (via Express). It contains several features, including networking protocols like HTTP, which are essential for developing online applications. It also makes it possible to install third-party modules via npm, the node package management.

HTML stands for HyperText Markup Language. Markup language is used to create the front end of web pages. Given that it is used to create the framework of a website, it acts as a skeleton. Cascading Style Sheets (CSS), a basic language, was developed to simplify the process of designing visually appealing web pages easier. The design of our website incorporates it. JavaScript is the computer language used to generate dynamic activity on our website. JS React It is a Javascript library used to design React JS user interfaces.

# 2. Requirements

   ## 2.1. Functional requirements

Answer a Question: Users can have the option to answer the asked questions by firstly viewing them. They can give their opinions/feedbacks.

Users should have an option to view related questions, manage their profiles, edit their profiles, passwords.

In the registration/login page, system should allow users to access page, register or login to their registered accounts.

The system should let users to share post via another app, share their questions, and select a category.

Only system admins have the right to access database.


  ##  2.2. Non-functional requirements

> Performance

• The database search must return results in no more than two seconds.

• Regardless of the response, the system must respond within 5 seconds of registration.

> Usability

• This application software supports users in addition to PCs. Users must therefore comprehend how to use computers. The user interface of the system should be satisfactory.

• It takes just two clicks for the user to reach the desired part.

> Supportability

• The codes ought to be simple to comprehend.

• The design architecture needs to be completely documented in every way.

• This project's object-oriented programming language enables the separation of tasks, making management simpler.

> Security

On this software, there are numerous protocols and standardizations.

• HTTPS (Hyper Text Transform Protocol Secure)

• SHA-256 (Secure Hashing Algorithm) 

• SHA-512 (Secure Hashing Algorithm)

> Reliability

• In 99% of cases, the database that the system utilizes responds to each search.


  ##  2.3. Constraints and assumptions


* Language:The open source development platform of nodejs, that is, javascript, used in the business logic layer will be used.

* Framework:Planning to use React JS and Express JS for the project's framework.

* Database:It is planned to use the mongo database, which can easily handle the heavy traffic flow.

* Timescales:SoruSor project is assumed to be ready for use in about 11 weeks.

* Testing:It is planned to use Agile Test Quadrants methods.

* Bug Fixing:Visual Studio compiles code to catch and resolve project and compiler errors, and run-time and run code to find dynamic errors, assuming bug fixes.

* New Feature Requests:Latest versions of all code software tools used in Mern Stack will be used. Popular effects, animations and templates etc. will be used to get a dynamic website look. is planned to be used.



# 3. Architecture

   ## 3.1. High-level overview of the software architecture

![image](https://user-images.githubusercontent.com/93494195/210178546-10ddabb1-45f0-4668-99e6-c3f1828f4fcd.png)


It consists of three tiers: client, server, and database.
Our application's architecture is based on a standard MVC model. Our client tier (View) will be written in Javascript, HTML, and CSS, with the framework ReactJS. The user will interact with this level of the architecture to access the features of our application.

The Business Logic Tier (Controller) will be written in NodeJs and ExpressJS, and it represents the Application Server that will serve as a communication bridge between the Client Tier and the Database Tier. This tier will serve HTML pages to the user's device, accept HTTP requests from the user, and respond appropriately.

MongoDB will be hosted on our Database Tier (Model). This is where we will keep all of the critical data that our application requires to function.

>  Used Technologies

* Back-End Programming : NodeJs for application server, MongoDB for Database
*  Front-End Programming : Express JS, HTML, CSS, Javascript, ReactJS

  ##  3.2. Detailed description of the components and their interactions

> HomePage:

When visitors enter a site, they want to see everything on their screen. They do not want to make any scrolling. The home page of this website is designed to attract the attention of visitors. It is easy to use and can see popular topics on the home page of the website. cannot use other functions. Visitors will want to become a member by seeing popular topics.

> SingUp:


When visitors enter a site, they want to see everything on their screen. They don't want to do any scrolling. That's why we decided to make the Homepage be the landing page. The most popular topics will be displayed on the main page so that the visitors can be interested in our website. So the main page is for visitors, not members. The potential user visiting the main page will notice that there are features such as liking and following popular questions and answers and will want to become a member.

> Category:

On the category page, the user can like and follow the topics she/he likes, and thus the user can see the popular questions and answers of these topics on the homepage.

In other words, it is aimed to facilitate the use of the website for the user.

> Question:

The Questioning Component is one of the most important components. Users can ask a question about a topic they are curious about or in a related category and follow the problem. They can like or rate the answers or block them. It is important not to use forbidden words when asking questions. can view the list. Users who use prohibited words can see the warning of the artificial intelligence integrated into the website from the warnings link.

> Answer :

There is also a special link for users that allows answering questions. In this link, the user can answer any question he wants. It is also an answering component that can be used to give an opinion without a question or to publish an article.

* The directions are intended for convenience and to please every user.

   ## 3.3. Diagrams or sketches of the architecture

> Activity Diagram

![image](https://user-images.githubusercontent.com/93494195/210980754-927578e8-d526-44e5-a801-33d6c7842d0b.png)




> Class Diagram

![image](https://user-images.githubusercontent.com/93494195/210174886-d35f74eb-802c-4729-a5f4-ee53469a1119.png)





# 4. Detailed Design

##    4.1. Detailed design of each component
> HomePage:
* Design  Class Hıerarcy:

 The home page is the first and foremost page of the design class. The other pages are subsets of this page.

* Processing Detail:

The home page should be interesting to visitors as defined above, and the home page will show popular topics. The homepage directs users and visitors to popular topics.

* Restrictions/Limitations:

Only users can read, follow and rate popular topics here.

* Processing Detail For Each Operation:

Learn More:

By clicking the learn more link under popular topics, the visitor and user will be able to see the answers and questions to the topic, as well as the relevant categories.

Follow Button:

Only users will be able to follow by clicking the follow button under each topic and thus receive notifications about that topic.

Rating:

Only users will be able to rate 1 to 5 under each topic.

Ask a Question  Button:

With this button, the user can go to the related question page.

Answer Button:

With this button, the user can go to the related answer page.

> SingUp:

* Design  Class Hıerarcy:

The sign up page in the links created above is one of the subpages of the home page.

* Processing Detail:

Only requires necessary information and email verification for the visitor to become a member easily.

* Restrictions/Limitations:

This page is designed for visitors only.

* Processing Detail For Each Operation:

Name,Username,Email,Birthday,RelatedArea and Password 

They must be filled by the visitor. Filling in each information will be mandatory.

SingUp Button

Registration will be completed with the Sign Up button.

> Category:

* Design  Class Hıerarcy:

It is one of the sub-pages of the main page. This page can be accessed with the search and visit link on the main page.

* Processing Detail:

Categories that may be relevant to the user at the moment are shown on the category page, and rating and following features are shown under each category. If the user wants to access other categories, a separate link is given for this.

* Restrictions/Limitations:

This page can be used by both users and visitors. However, only users can use the like and follow feature.

* Processing Detail For Each Operation:

Follow Button

With this button, the user can follow that category and receive notifications.

Rating:

Users will be able to rate 1 to 5 under each topic.

> Question:

* Design  Class Hıerarcy:

 It is one of the sub-pages of the main page. This page can be accessed with theAdd a Question link on the main page.

* Processing Detail:

On this page, users can ask questions on any subject they want and upload photos or videos related to the question. The website specific to this page displays a warning message about banned words.

* Restrictions/Limitations:

 Only users can add a question.

* Processing Detail For Each Operation:
Add a Question:

In the given field, the user must write her/his question.

Ask Button:

With this button, the user can publish her/his question.

Add Video or Photo:

In this section, the user related to the question can upload photos or videos. However, this section is checked against abuse by our artificial intelligence.

Forbidden Words Link:

In this link, the user can look at the list of prohibited words, warnings and rules of the website.

> Answer :

* Design  Class Hıerarcy:

 It is one of the sub-pages of the main page. This page can be accessed with Answer a Question  link on the main page.

* Processing Detail:

On this page, users can reply to any topic they want or publish a topicless answer (a post, an idea, a news, etc.).

* Restrictions/Limitations:

Only users can answer a question.

* Processing Detail For Each Operation:

Answer a Question:

In the given field, the user must write her/his answer.

Answer Button:

With this button, the user can publish her/his answer.

 ##   4.2. Interfaces between the components

![image](https://user-images.githubusercontent.com/93494195/210610825-5db5dc59-94d5-485b-8c99-2956e32701b2.png)


> HomePage:

![image](https://user-images.githubusercontent.com/93494195/210610947-eefd9417-107b-4dc2-92be-64477929c53d.png)



> SingUp:

![image](https://user-images.githubusercontent.com/93494195/210624371-9786787d-cd5f-47a1-bfd7-a9e5dfd523c2.png)



> Category:

![image](https://user-images.githubusercontent.com/93494195/210610885-4ceb6f33-f0bc-4553-ab14-db64845e5097.png)


> Question:

![image](https://user-images.githubusercontent.com/93494195/210610979-7233064f-bb4b-4491-9a50-51a0b65de544.png)


> Answer :

![image](https://user-images.githubusercontent.com/93494195/210620695-1b338890-41ed-4eba-952b-db505c806ff9.png)


 ##   4.3. Data structures and algorithms used

> Ordered Array:

As advantages:

 Fast adding.

 Elements can be called out of order.

As  disadvantages: 

Slow search, slow delete, and limited functionality.

> Distributed Hash Table:

As advantages:

It is aimed to create a dynamic database using the hashing method or distributed hash table on our SoruSor website, where we use MongoDB, a Nosql-based database.

At the same time, we use distributed hash table Javascript on our site, which is suitable for fast storage and fast search for arrays and objects.

As  disadvantages:

Slow delete, slow access if key is unknown. Causes insufficient memory usage.

> Server Selection Algorithm:

As advantages:

A fast sorting algorithm can be designed with selection sort, which can be used in the server program.

The purpose of this server algorithm is that the user can do a quick search while using the website. Thus, a dynamic website is aimed.

As  disadvantages: 

If it turns into a website with many topics, the SoruSo site may run slow as this algorithm gives errors or consumes too much memory. This negatively affects the dynamic website feature of the SoruSor site. Therefore, quick sort can also be considered instead of this algorithm.

> Backtracking Algorithm:

As advantages:

We assume that the backtracking algorithm, which is an heuristic algorithm, is an algorithm that can be used for the filtering feature of our website.
This algorithm, which is used in the labyrinth, tries every path that goes to the target, if the target cannot be reached, it returns and continues on a different path.

With this feature of the algorithm, it determines all the bad words in a list that we have created in the database as a target, and if the user has used one of these bad words, it is detected by backtracking search.

As  disadvantages: 

While searching for words that are forbidden to use the backtracking algorithm, it should be prevented from searching for a word that has been searched before. Otherwise, it will cause time and memory loss.

> Stack:

As advantages:

It can be an advantageous data structure for the latest database components and memory management.

it can also be useful for backtracking.

As  disadvantages: 

However, due to last in, first out feature, it is difficult to reach the desired component, so it may waste memory.

# 5. User Interface Design

 ##   5.1. Description of the user interface

This is the main UI (user interface) of the project. Users can access Communities (which are topics), hot and new questions, see the question of the day, preferably add a new question and generally control their way of feed. The color which is chosen for the website is blue, since etymologically, the term "true blue" has been used to describe trustworthiness for centuries.

  ##  5.2. Mockups or sketches of the user interface

![image](https://user-images.githubusercontent.com/93494195/210628729-e46264ad-2635-4358-b955-ab257174ba38.png)



# 6. Implementation

  ##  6.1. High-level description of the implementation plan

The major goal of SoruSor is to create in our nation a platform for questions and answers that is based on scientific knowledge sharing. There is no shortage of topics at all on SoruSor.Depending on the subjects you've selected, you can search for questions and answers; these results will show up in your feed.There are several topics covered, including science, arithmetic, philosophy, cinema, photography, mobile apps, baking, and creative writing.The vast bulk of the content on the website and mobile app was provided as a gift by people all around the world and is highly informative and helpful.While some of the queries are factual in nature, others seek an expert's insight or speak to the author's own experiences.People discuss their personal experiences—both good and bad—on this topic.It genuinely gives you a new perspective on a variety of subjects. Here, there's also a system of upvotes and downvotes.Your comment will get better the more upvotes it receives.On SoruSor, there is also an a.i. learning system that makes sure that there are no aggressive or destructive comments or responses.

 We aim to complete the project by June 23.
There are several dangers associated with the project, such as the inability to access enough artificial intelligence resources and libraries or the inability to achieve some of the requirements required in the project.


 ##   6.2. Dependencies and external libraries

HyperText Markup Language is referred to as HTML.The front end of web pages are made using markup language.It serves as a skeleton since it is utilized to build a website's structure.

A straightforward language called CSS, or Cascading Style Sheets, was created to make the process of creating attractive web pages simpler.It's used in the layout of our website.

The programming language JavaScript that is utilized to provide our website dynamic activity.

For creating responsive web apps and websites, Bootstrap is a suite of open-source, free technologies.The most popular CSS framework for developing responsive, mobile-first websites is this one.Today's webpages are fully browser-compatible .
 
React JS It's a Javascript library used to create user interfaces for React JS.React makes it possible to create intricate apps that allow for the loading of new data without reloading the web page, improving app performance and providing users with a more enjoyable experience.Better interoperability with some other JavaScript libraries and tools is made possible by this.

The Node.js web app framework Express JS is a simple, minimalistic web framework. It has several capabilities that make creating web apps much simpler and faster than it would be if Node.js were the sole option.

An open-source document database called MongoDB ensures consistency in app data and was designed with scalability and developer creativity in mind. With its extensive capabilities, MongoDB bridges the gap between quick and flexible important stores and database systems.
A JavaScript execution framework called Node.js is used to create back-end applications (via Express). It has a variety of capabilities, including networking protocols like HTTP, that are necessary for creating web applications. Additionally, it enables the use of npm, the node package manager, to install third-party modules.


  ##  6.3. Development and testing environment

We employ the following development tools: Node.js software for the backend, Express JS for the frontend, MongoDB for the database, and React for the backend.

After the product demo is made, we intend to evaluate the first version's user experience. In terms of the software, we intend to do performance tests for React, MongoDB, Express.js, and Node.js using their respective test code sequences.


# 7. Testing

  ##  7.1. Description of the testing strategy

Testing that corresponds to the guidelines and concepts of agile software development is known as "agile testing." Agile testing approach is continuous rather than sequential . Software testing is now the duty of the entire team thanks to Agile and Agile Testing, and quality is no longer simply the tester's job. Testing becomes more proactive and systematic when faulty findings continue to be produced rather than problem identification. It makes reference to Agile tenets. Customer demands and customers are its main priorities. Testing starts, and testing and development are continuously integrated.

The time provided for a certain project phase is known as a sprint. When the sprints are finished, the project is deemed to be finished. Team members may dispute on whether the project's development has been adequate, but at a certain point in the process, no further work will be done on this subject. The project's remaining phases will continue to be developed according to their own timelines.

![image](https://user-images.githubusercontent.com/93494195/210628782-d285c580-71d0-4280-b919-c509ccaba3bc.png)



The general concepts of the Agile method are:

• It's critical to please the client.

• Put an emphasis on making software that regularly functions. Delivery must occur as soon as practical.

• Businesspeople and developers should collaborate on the project from beginning to end.

• Motivated individuals should continue working on projects. They should be given the assistance they require as well as a proper atmosphere. To do their duties, they must be secure.

The finest method of informing a team is face-to-face communication.

The main indicator of progress is working software.

Agile methodologies encourage sustainable growth.

• Technical prowess and smart design require constant effort to improve agility.

• It is acknowledged as the art of optimizing unfinished business and that simplicity is crucial.

• The finest designs are typically produced by self-organized teams.

• Consider how the team can be more successful at regular intervals, and modify behavior as necessary.


   ## 7.2. Description of the different types of tests

Three complementary techniques are mainly used in Agile Testing.

 *Test-Driven Development:It is a strategy made up of a series of five steps. It is really built around the concept of "How can I deliver the requirements before I start developing code?"

-Create one unit test.

-Check the test's functionality.

-create the code and run the test.

-Rework it. (Refactor till the test for the prepared code is passed.)

 *Behavior-Driven Development:It concentrates on making TDD application processes better.

In actuality, it frequently focuses on identifying and addressing the underlying causes of delays and issues. For root cause analysis, the "5 Whys" approach is applied. This principle's central question is "Why?" As the name implies, five times in a row. is to utilize questioning to identify the underlying issue. Going deeper is impossible if the core cause is identified in the third question, and updating the pertinent process or operation is required when going deeper if the underlying cause is not identified in the fifth question.

 *Acceptance Driven Development:The primary goal of this technique is to validate requirements and acceptance criteria. It operates on the principles of open communication, teamwork, and clarity. All stakeholders are involved in defining the acceptance criteria. Acceptance tests are a group of tests that must be completed in order for the program to be deemed complete. It is often executed at the conclusion of the software development cycle.

Before beginning development, commonly accepted acceptability testing is automated. It guarantees that each project participant is aware of the tasks at hand. Automated tests don't have to be conducted only at the end of a project when using the ATDD methodology.
Making tests that are appropriate is the aim. automatically carries out when code is modified. While it offers an impartial gauge of development, it mostly relies on features and user stories to ascertain complexity.


  ##  7.3. Test plan and test cases
The Agile test plan details the many kinds of tests carried out throughout this cycle, such as the testing environments, infrastructure, and test results. A test plan is created and modified for every release in an agile approach. Typical Agile test plans include:

-Testing new functionality is the test's scope.
-Testing levels or types based on the complexity of the features
-Infrastructure Assessment Mitigation or Risk Plan sourcing Load and Performance Test
-Deliveries and Achievable Goals

The Agile Testing Quadrants
The agile testing quadrants serve to clarify how agile testing is carried out by dividing the entire process into four quadrants.

*Innovator Quadrant

This quadrant's primary focus is on the internal code quality, and it comprises of test cases that are technology-driven and built to help the team, including

-Unified tests
-element tests

*Second Agile Quadrant

It includes test cases that are applied to help the team and are driven by business. This quadrant concentrates on the specifications. The type of test carried out during this stage is

-testing of probable situation and workflow examples
-User experience testing using prototypes
-testing in pairs

*Third Agile Quadrant

The comments from this quadrant is sent to quadrants one and two. Automation testing may be carried out using the test cases as a foundation. Numerous iteration reviews are conducted in this quadrant, which increases consumer confidence in the product. Testing conducted in this region is

-Usability Evaluation

-Investigative Testing

-customer testing in pairs

-Testing in groups

-testing for user acceptability

*Fourth Agile Quadrant

Performance, security, stability, and other non-functional criteria are the main focus of this quadrant. The application is designed to offer the intended value and non-functional aspects with the aid of this quadrant.

-tests that aren't functional, like stress and performance tests

-security examinations with regard to hacking and authentication

-testing of the infrastructure

-testing data migration

-Scalability evaluation

-a load test


# 8. Maintenance

  ##  8.1. Description of the plan for maintaining and updating the software, process for track and fix bugs

  Our plan to maintain and update the software and process for tracking and fixing bugs for our Website is as follows:

* Every 7 days, the database logs and web server logs will be checked for errors.

* If there is an error after the check, it will be aimed to be corrected within the same day so that users do not experience problems.

* Apart from the control done every 7 days, an area will be created so that users can report possible bugs on our site.

* If a bug is reported to the system by the user, our goal is to resolve this issue within 24 hours.

* In addition, we aim to have a system that receives requests and recommendations from users other than bugs, collects them on a weekly basis and turns them into a report.
 

# 9. Conclusion

  ##  9.1. Summary of the design

In this document, the details of the project “SoruSor” were given.

This project is useful and helpful since a great way to find out what others in your industry are thinking, gives you an up-to-date summary of the most recent changes in your industry. Finally, you may use the Question Database on SoruSor to identify the greatest questions to pose to your customers or clients.

As previously indicated, SoruSor’s primary-targeted feature incorporates a system that makes use of artificial intelligence and machine learning to ensure that no inappropriate or violent statements are uttered. This protects users from dangerous material and ensures that they won't experience any unwanted impacts. 

When questions and answers are transmitted to the server for this project, a filtering mechanism is used to examine each one, look for inappropriate words and phrases, and remove them from the site. Spam filters use a range of criteria and standards to evaluate pre-written assertions. For instance, spam filters scan your headlines and sentence content for words like profanity and insults.

   ## 9.2. Open issues and future work
There could be some issues regarding the filtering AI System. These are mainly about its speed, when users reach to the website and ask their questions, the filtering system must rapidly analyze and detect the possible problems regarding the user’s question. With some thinking/designing processes, these problems could be handled.

SoruSor can be improved in the future work, the AI system can be fastened. UI improvements can be done with the evolution of the user interface / user experience technology. It can be modernized over time. A hashtag system can be added.


