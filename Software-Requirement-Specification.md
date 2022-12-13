# 1. Introduction
## 1.1.Purpose

The purpose of this document is to describe our website called SoruSor. Our aim with this website is to convey the right information and the opinions of the people on the issues that do not require the right information, to the person asking the question in the fastest way possible. The project's requirements are described in full in this paper. It represents the suggested software features, limitations, and features that have been defined.

## 1.2.Scope of Project

The Web is gradually developing into a terrific resource for solutions to a range of unconnected problems due to the large amount of information that is now accessible online. Search engines like Google are frequently used by users to find the information they need online. It is common knowledge that not everyone has the same level of Google proficiency. While some people can locate information fast and accurately, others might not be able to. Thanks to this website, the right information and the opinions of the people on the issues that do not require the right information are conveyed to the person asking the question, and it is ensured that the person can easily access the information. Although there are such sites for foreigners, there is no easy-to-use and reliable questioning site for Turkey. The user interfaces of some sites that are in use in Turkey and that serve the same purpose are not sufficient and they cannot provide the desired information in a comfortable and professional way.

The purpose of our SoruSor site is to serve this purpose by providing users with a beautiful and effective user interface, using a technology that is mostly based on user votes, understanding the main idea and preventing elements containing insults, violence and offensive attitudes, with accurate information resources based on the opinions of experts or opinions on a subject. aimed to do. This website allows users to access the right information effectively and quickly. At the same time, it prevents users from accessing harmful content while accessing this information. This project provides users with easy use and access. Thus, users access our website to get accurate information and to get the opinion of other users about a subject.

On our website, you may search for questions and answers based on the themes you select, and the results will show up in your feed. It covers a variety of topics, including physics, arithmetic, philosophy, movies, photography, mobile apps, food, and creative writing. Users may customize their feeds and conduct interest-based searches. People from all around the world have provided a lot of really useful and instructional content to the website and mobile app. Some of the inquiries are factual and impartial. Others connect to personal experience or call for a professional opinion. People discuss their personal experiences in this area, both good and bad, giving other users a chance to weigh in and get fresh insight. There is also a plus and minus vote system in the answers section. The more upvotes you get, the better your answer will be. Also, SoruSor has an artificial intelligence/machine learning system that ensures that there are no harmful, violent comments/responses. In this way, users are prevented from seeing harmful content and it is ensured that they are not badly affected.

#  2. General Description
## 2.1.Glossary

## 2.2.User Characteristics

Mostly, the students who want to reach the right information and there will be people who have knowledge on a certain subject or who want to receive/give ideas.
## 2.3.Overview of Functional Requirement

There are two types of users who are also actors, such as the person asking the question and the person answering the question.

Person who asking the question:
*  Can register to the system or log in to the system if you have an account.
*  Can browse the questions asked and their answers 
*  Can see the list of unanswered questions.
*  Can customize homepage flow.
*  There are suggestions and customizations that will allow users to spend more time on the platform.
*  Can like answers.
*  Can see questions and answers from all over the world.
*  Seeing and accessing harmful content is prevented.

Person who answered the question:
*  Can register to the system or log in to the system if you have an account.
*  Can browse the questions asked and their answers
*  Can see the list of unanswered questions.
*  Can customize homepage flow.
*  Can like answers.
*  He/she can answer questions matching his field as an expert.
*  Can give an opinion to the questions of users who do not want objective information.

#  3. Requirement Specification
## 3.1 External Interface Requirement 
###  User Interfaces
###  Hardware Interfaces

• This system, as a web system, can be accessed via computers. Online video and audio are supported by our technology. These are supported by hardware on the system.

###  Software Interfaces

• Because the system will be used online, it will be compatible with all web browsers. SQL database management systems are used to store user data. SQL is a database management technology that enables quick data management. 

###  Communication Interfaces

• Because the system's many components are dispersed, communication between them is critical. However, because the underlying web operating systems handle the system, it makes no difference how the connection is established.

## 3.2.Functional Requirements
###   Profile Management Use Case
###   Options Menu Use Case
###   Register-Login   Use Case
###   Feedback Mode Use Case  
> Use Case:

• View Top Questions

•View Feedbacks

•Give a Feedback

•Connect the Database

•Control for Security
> Diagram:

![image](https://user-images.githubusercontent.com/93494195/206909826-9b388eb2-ca0c-4148-a7a4-aa5185f82ca1.png)

> Use Case:Profile

•View Releated Areas

•View Account Detail

•Manage Profile

•View Asked Question

•Edit Profile

•Edit Password


> Diagram:

![](https://user-images.githubusercontent.com/76431402/206928472-4586fde5-1a92-4eb6-a2a2-29dfc63fd323.jpg)

> Use Case: Registation & Login

•Register

•Login

•Update User Table

•Access

•Authenticate User Details
> Diagram:

![image](https://user-images.githubusercontent.com/99600860/206929947-da3c29c8-eff2-458d-a309-10db50eb2f08.png)

> Use Case: Add a Question

* Add a Question
* Select a Category
* Choose Access
* Filter Validation
* View Asked Questions
* Share Post via Another App
* Share the Question

> Diagram:

![usecase ddy](https://user-images.githubusercontent.com/116029726/207430410-09813c81-4524-4292-8134-03594a0e5740.PNG)


> Brief Description:

> Initial step-by-steo Description:


 ##  3.3. Non-Functional Requirements
   ###  Performance
•	When searching the database, the results must be displayed in no more than 2 seconds.

•	Following registration, the system must respond within 5 seconds, regardless of the response.


   ###  Usability
•	In addition to PCs, this application software supports  users. As a result, users must understand how to use computers. Users should be satisfied with the system's interface.
   ###  Supportability
• The codes must be easy to understand.

• The design architecture should be thoroughly documented in all aspects.

• The object-oriented programming language used in this project allows jobs to be separated and thus easier to manage.
   ###  Security
There are several protocols, standardizations on this software. 

• HTTPS (Hyper Text Transform Protocol Secure)

   ###  Reliability
• The database that the system uses responds to each search within 99% of the time.



##  4. References