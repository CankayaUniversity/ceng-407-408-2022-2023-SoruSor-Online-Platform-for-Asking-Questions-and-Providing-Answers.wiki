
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

# 3. Architecture

   ## 3.1. High-level overview of the software architecture

![image](https://user-images.githubusercontent.com/93494195/210178546-10ddabb1-45f0-4668-99e6-c3f1828f4fcd.png)


  ##  3.2. Detailed description of the components and their interactions

> Filter System:

> SingUp:

> Login:

> ManageProfile:

> Category:

> Question:

> Answer :

   ## 3.3. Diagrams or sketches of the architecture
> Activity Diagram

![image](https://user-images.githubusercontent.com/93494195/210041663-48b5e593-f011-4ac7-af4c-be2d2cd18966.png)



> Class Diagram

![image](https://user-images.githubusercontent.com/93494195/210174886-d35f74eb-802c-4729-a5f4-ee53469a1119.png)





# 4. Detailed Design

##    4.1. Detailed design of each component
> Filter System:

> SingUp:

> Login:

> ManageProfile:

> Category:

> Question:

> Answer :

 ##   4.2. Interfaces between the components
> Filter System:

> SingUp:

> Login:

> ManageProfile:

> Category:

> Question:

> Answer :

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

  ##  5.2. Mockups or sketches of the user interface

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

https://www.npmjs.com/package/react-performance-testing

# 7. Testing

  ##  7.1. Description of the testing strategy

   ## 7.2. Description of the different types of tests

  ##  7.3. Test plan and test cases

https://www.guru99.com/what-everybody-ought-to-know-about-test-planing.html


# 8. Maintenance

  ##  8.1. Description of the plan for maintaining and updating the software, process for tracking and fixing bugs

  Our plan to maintain and update the software and process for tracking and fixing bugs for our Website is as follows:

* Every 7 days, the database logs and web server logs will be checked for errors.

* If there is an error after the check, it will be aimed to be corrected within the same day so that users do not experience problems.

* Apart from the control done every 7 days, an area will be created so that users can report possible bugs on our site.

* If a bug is reported to the system by the user, our goal is to resolve this issue within 24 hours.

* In addition, we aim to have a system that receives requests and recommendations from users other than bugs, collects them on a weekly basis and turns them into a report.


# 9. Conclusion

  ##  9.1. Summary of the design

   ## 9.2. Open issues and future work
