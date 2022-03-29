# Introduction
## Motivation
 In recent years, interest in keeping pets has been steadily increasing. As a result, many people started raising pets. However, this increase has also caused an increase in the 'abandoned animals' problem of abandoning pets, which is now one of the big social problems. Through these facts, we have worked on a project to create a community where not only people who raise pets but also people who want to share or get information about abandoned animals, that is, people who have a high interest in animals, can gather.
## Scope of the system
 Our system consists primarily of a community system. Within the community system, bulletin boards with various topics are organized to easily share and check desired information, and because there is a comment system in the post, it is possible to share questions or additional information in one post.
 The expert counseling system was implemented similarly to the bulletin board of the community system, but it was configured to protect users' privacy by allowing ordinary users to check only what they wrote, and expert users to check everything.
 In order to use the community, a user account must be created and registered in the membership system. The account is divided into two types: end-user and expert-user, limiting the functionality that can be used in different systems depending on the type. In addition, when signing up for expert users, photos such as related certificates were uploaded so that administrators could access the community after verifying their qualifications.
 It also supports the abandoned animal search system to quickly check information about abandoned animals. It is connected to the Abandoned Animal Inquiry API and configured to search all abandoned animal information entered into public institutions with detailed conditions.
## Objectives and success criteria of the project
 As you can see from the Motivation section, the goal of our system is to build a community where information about pets and abandoned animals can be gathered in one place to share and check them comfortably. 
 The criterion for achieving this objective is first the smoothness of the community system. Since the core of our system is the community function, if a community system that allows users to communicate does not work properly, it can be seen as a failed system. Therefore, the first goal is for the community system such as posting lists, writing, and comments to work properly. The second is the combination with the abandoned animal inquiry system. It is very difficult to handle information about abandoned animals with information shared by ordinary users. Therefore, we combine API on new abandoned animal information provided by government agencies with our community system to provide rich information on abandoned animals. The third is communication between general users and professional users. The third is the participation of animal experts. In general, pet owners should visit animal hospitals or specialized institutions to listen to experts' opinions, but our system encourages expert users who want to communicate directly with pet owners to share expertise and consult with ordinary users.

# Current System
## HOLA PET
HOLA PET is a community application that recommends pet-related services. There are many functions such as information about pets, news, and recommendation of places to go with pets. There are also categories of abandoned animal adoption. It is a structure that can be inquired sequentially, and no search function is provided. Touch a photo of an abandoned animal to see detailed information about the abandoned animal. It also provides essential information such as name, breed, age, gender, and weight, as well as essential information to know in order to adopt, such as adoption conditions and contact information for adoption counselors.
Posts and pet-related information from HOLA PET are also available to non-members. But user need to log in to write. When registering as a member, enter the mobile phone number and check the duplicates. And enter the password. After entering nickname, email, and authentication number, user must agree to the terms and conditions to sign up. When writing, there is a constraint that requires at least one letter. And I can upload pictures. What users write to the community can be left comments by other users. HOLA PET only supports Korean.

## 아지냥이
아지냥이 is an application that focuses on managing pets by individuals rather than communities. User can ask questions about user’s pets through chatbots about health information, behavior information, and parenting information. It also supports one-on-one consultation with experts. When a user leaves a question post, an expert, such as a veterinarian, leaves an answer to the post.
There is also a category of abandoned animal adoption in 아지냥이. Animals in shelters can be checked by choosing a region, breed, and period. Touching pictures of abandoned animals allows user to know the characteristics of abandoned animal rescue sites, fur color, age, and weight, as well as the contact information and location of animal protection agencies, and to make phone calls immediately. In addition, there are several bulletin boards when writing in the community, so users can write after selecting the bulletin board. 아지냥이 is also a system in which non-members can access writing, but only members can write. Membership can be registered using SNS-linked logins, and registration is possible only when user enter name, date of birth, and authenticate mobile phone number. 아지냥이 only supports Korean language.
 
# Proposed System
## Overview
### Requirements Prioritization
![image](https://user-images.githubusercontent.com/68338919/160615447-67df12b7-99a0-4a6e-9b8a-18a0598e7aad.png)


### Most Appropriate Modeling & Pattern
**Structural Model**

![image](https://user-images.githubusercontent.com/68338919/160615548-b70864ba-1acb-4cf9-956f-940d88eb0080.png)

The above structural model is most appropriate to understand the overall structure of our system.

**Model-View-Controller**

MVC patterns are one of the most commonly used patterns for implementing web applications, consisting of Model that works with system data, View that defines how the data is presented to the user, and Controller that passes the interaction to the model and view.

![image](https://user-images.githubusercontent.com/68338919/160615752-4cb9033b-775a-449e-b8bc-58a608b8eb56.png)

we applied MVC patterns that are simple to apply and good to apply Agile methods to our system.

## Functional Requirements
1.	A user shall be able to select and sign up with an end user and an expert user.
2.	When the sign-up process is completed, A system shall be able to send a verification email to the email user wrote to confirm that it is a valid email.
3.	A user shall be able to upload relevant certificate photos when sign up as expert users.
4.	A user shall be able to see a list of new posts and highly recommended posts.
5.	A user shall be able to write new post, upload photos, and write comments on bulletin boards subdivided according to the subject.
6.	A user shall be able to delete their posts at all times.
7.	A user with administrative privileges shall be able to delete postings from other users.
8.	A user shall be able to search for abandoned animal information through the abandoned animal inquiry service provided by the data.go.kr

## Non-Functional Requirements
### Usability
1.	The system should be available on desktop, laptop and mobile devices.
2.	The system should be easily configured so that anyone can use it intuitively.
3.	Use words and icons that anyone can recognize.
4.	A simple and easy-to-understand manual should be provided to increase users' understanding of the system.
5.	It excludes fancy elements as much as possible so that users can use them comfortably.

### Reliability	
1.	Services should be available 24/7 unless notified in advance.
2.	All data should be stored on a server with sufficient safeguards.
3.	Unauthorized users should not be able to use or store data.
4.	The occurrence of errors shall not exceed 5% of the total number of requests per month.

### Performance
1.	The time to move to another page should be no more than 5 seconds.
Storing data on a server should take place within 10 seconds.
2.	When loading data from the server, it should take less than 5 seconds.
3.	When loading posts from a bulletin board, only 15 posts per page should be loaded.
4.	The size of the photo file to be used for posting shall not be more than 1MB.
 
## System Models
### Context Model
![image](https://user-images.githubusercontent.com/68338919/160616158-3212c9ac-ce22-4a5c-a029-aed92421e3d7.png)

### Process Model
**1.	Membership System**

![image](https://user-images.githubusercontent.com/68338919/160616216-27cc95bc-ac1b-4efa-bade-294f71f2455f.png)

**2.	Counselling System**

![image](https://user-images.githubusercontent.com/68338919/160616448-1d0c48d2-6c47-42d8-ac05-42a2fe879224.png)

**3.	Post System**

![image](https://user-images.githubusercontent.com/68338919/160616469-04a134ad-fd28-4acf-baf2-57f1e182b4e1.png)

**4.	Abandoned Animal Search System**

![image](https://user-images.githubusercontent.com/68338919/160616484-a8221758-9ba7-41ba-8ce1-9d1c0eac884e.png)


### Interaction Model
1.	Use Case Diagram

![image](https://user-images.githubusercontent.com/68338919/160616529-f8a1ff7f-97e6-488e-80d9-7bcb38e7dcec.png)

Actors:<br>
User - Users are divided into general users and animal expert users.<br>
Abandoned animal API - It provides information about abandoned animals.<br>
Authentication system: It authenticates user's identity.

Sign up:<br>
It allows only authorized users to use pet's tree. When a user requests sign up, the authentication system completes the sign up after authentication.

View user’s post:<br>
Users must log in to see other users' posts. Users can select any post to read it and write comments on it.

Writing a post:<br>
Likewise, users need to log in to write a post. Users can select the category that corresponds to the post and write the post. users can modify it at any time and write comments. For professionals, expert users can select categories that can only be created by experts.

View abandoned animal’s info:<br>
Load and show user-selected information about abandoned animals from abandoned animal API.

2. Sequence Diagrams
Sign Up

![image](https://user-images.githubusercontent.com/68338919/160616872-82704074-f02f-47b9-b41f-ef89453f9680.png)

If a user wants to sign up, receive entered data by the user according to the sign-up form. User DB checks whether an existing user is using the ID, nickname, etc.  and shows the result to the user.
If user have entered the correct information, the authentication system will request to authenticate users. It shows the result according to the completion or failure of the authentication.

View User’s Post

![image](https://user-images.githubusercontent.com/68338919/160616944-a0dba0a9-d082-4fbe-a028-6c362ee30aba.png)

Users must be logged in to view posts. If users log in and select the post users want, the community DB will show the post and the user will be able to write comments on it.

Writing Post

![image](https://user-images.githubusercontent.com/68338919/160616999-e9de1728-4231-490c-be38-b55cbb1f01a1.png)

Users need to log in to write a post. After logging in, select the desired category. If the user rating is "experts", they can select a category that only allows to write "experts". Choose a category and write according to the form. If user do not follow the form (for example, when do not select a category or enter a title), user must rewrite it, and if user write it correctly, user and other users can write comments on the post.

View Abandoned Animal’s Info

![image](https://user-images.githubusercontent.com/68338919/160617030-b5aaa125-f29f-4128-b500-94baeb534ba0.png)

As above, Request information about abandoned animals is only possible when logged in. If users choose an animal user want, load animal’s information through the abandoned animal API and provides it to the user.

### Structural Model
![image](https://user-images.githubusercontent.com/68338919/160617099-70237c92-4ba4-44ff-86ab-0e75efd05ac7.png)
![image](https://user-images.githubusercontent.com/68338919/160617124-388c2015-41f4-4a41-9c2f-d339b5f697d7.png)
![image](https://user-images.githubusercontent.com/68338919/160617186-599408a9-d9e6-444d-aca3-8c5c2a6477fd.png)
![image](https://user-images.githubusercontent.com/68338919/160617206-9411f7a3-f02d-4417-a51f-eea73a2cd8fd.png)
![image](https://user-images.githubusercontent.com/68338919/160617238-826b0f5f-63bd-4f61-b84c-112ce3280e6a.png)
![image](https://user-images.githubusercontent.com/68338919/160617252-a0451835-54e1-457b-9490-4f703f9618d8.png)
![image](https://user-images.githubusercontent.com/68338919/160617279-f291b212-20cc-4716-8ed7-b67dda1c03a9.png)
![image](https://user-images.githubusercontent.com/68338919/160617295-5746914c-8f69-4202-9970-b4519da380cd.png)
![image](https://user-images.githubusercontent.com/68338919/160617319-00b23985-7f77-4ef2-b839-ee940e91eb62.png)
![image](https://user-images.githubusercontent.com/68338919/160617326-19359877-d09a-45d6-bcac-1cac242156e7.png)
![image](https://user-images.githubusercontent.com/68338919/160617448-ac81a890-67fc-492d-babd-7ab57447a4f3.png)

3.4.5	Behavioral Model
**Data-driven**
Activity diagram of log-in function

![image](https://user-images.githubusercontent.com/68338919/160617614-55efb822-3541-49ef-9900-43373dcbf2bb.png)

Data flow of posting in community

![image](https://user-images.githubusercontent.com/68338919/160617624-c4d93400-7ab9-4e72-8c58-7a5031dbcb90.png)


**Event-driven**
State diagram for overall application operation

![image](https://user-images.githubusercontent.com/68338919/160617680-63feb775-db0c-4163-9807-2c7c3f27a04f.png)


## Architecture Design
### Architectural Design Decisions
**Is there a generic application architecture that can act as a template for the system that is being designed?**

 Our system is a system that allows users to write information and share such information with other users, so the information entered by the user should be stored in the central database so that it can be checked at any time. Therefore, Client-Server pattern can be seen as a suitable application architecture for our system. 

**What will be the fundamental approach used to structure the system?**

We will structure our system on the premise of a server that handles requests from the Client and displays responses from users and manages databases. It will also use Java, a language capable of developing Android, and Android Studio, a dedicated IDE, as it will develop a system that works on the Android platform.

**How will the structural components in the system be decomposed into sub-components?**

Too small subcomponents are a factor in performance reduction. Pets ‘tree’s main functions can be largely divided into two: search function for abandoned animals and interact function with users through writing posts and commenting. DB access is also divided into two categories: abandoned animal API and pet ‘tree system DB, which can lead to performance degradation due to increased latency if large amounts of data are loaded at a time. Therefore, if abandoned animal API uses search conditions such as region and variety to retrieve data that only meets those conditions, and Posts displays only a certain amount of data on one page, it will be able to reuse the same components and only change the data.

**What architectural organization is best for delivering the non-functional requirements of the system?**

Pet's tree has the following non-functional requirements. (Examples are part of non-functional requirements.)
* The system should be available on desktop, laptop, and mobile devices.
* All data should be stored on a server with sufficient safeguards.
* Unauthorized users should not be able to use or store data.

If we use firebase, we can satisfy these requirements. The user authentication function provided by firebase allows only authorized users to use pet's tree. firebase is also a mobile and web application development platform, so it easy to use in Android studio. Data storage and management can also be done easily.

**How will the system be distributed across hardware cores or processors?**

First, we will use a system that does membership authentication, such as Firebase, because we will be entitled to access the application. Therefore, when using an application, the Internet must be always connected, and there must be a data base that manages the community's posts and bulletin boards. It also requires a GUI of the operating system of the smartphone because it will implement the application visually.<br>
Additionally, a Location or GPS system may be needed, as we will also put an API in the application to look up abandoned animals.

**What architectural patterns or styles might be used?**
Pipe and filter patterns are difficult to dynamically change the data type due to the predetermined data types sent and received from the data stream, making them difficult to use in systems that interact with users such as our system.<br>
The server-client pattern can manage many clients and data at the same time, making it effective for the system we are creating.<br>
Repository patterns are useful for managing large amounts of data. However, once broken, all components are unusable, so there is a risk. Our system will also not use this pattern because our system does not cover vast amounts of data.<br>
The layered architecture is useful when there are a lot of sub-systems, and our system does not have a lot of sub-systems, so it would be better to use a different pattern.<br>
MVC patterns are one of the most used patterns for implementing web applications, consisting of Model that works with system data, View that defines how the data is presented to the user, and Controller that passes the interaction to the model and view. We are going to use MVC because we must develop it quickly with the app.

**What strategy will be used to control the operation of the components in the system?**

We decided to use the Android application to manage the operation in the system. The mobile application was highly accessible, suitable for the purpose of our project to create an online community, and we decided that we could implement the program in a short period of time because all the team members had experience in development. Although there was a Web with similar advantages, it was rejected because no team member had ever experienced web development.<br>
It is easy to control the operation of the components in the system. Because mobile devices require users to perform simple operations. Touching the screen causes the action we intended. It's really simple. It is easy to restrict and induce users' behavior. So we decided to use the mobile application.

**How should the architecture of the system be documented?**

We will use GitHub as a development tool. GitHub is very useful when documenting the software development process. This is because it can indicate who, when, what code, and why committed. This can make smooth feedback between team members and helps them check quickly even if an issue occurs.<br>
Kakao Talk is used for meetings, which is also an important means of documenting. It has the advantage of being able to check the information needed for the project at any time because not only conversation records are stored in the chat room, but also files and images are stored on the server.

### Views
**Logical View**

![image](https://user-images.githubusercontent.com/68338919/160618287-394c6d9b-fee3-4f92-af4d-10b171a51976.png)

A logical view can show what functions end-user can use through key system structures. Our target users receive the data we provide visually and conveniently through the application.

**Physical View**

![image](https://user-images.githubusercontent.com/68338919/160618315-1ba77574-b999-412c-9f2f-85781e908435.png)

The physical view represents the distribution between the components of the system hardware and the software. Since our system consists of applications, we demonstrate the relationship between smartphones and servers, APIs, etc.

**Development View**

![image](https://user-images.githubusercontent.com/68338919/160618356-00c427e6-16f1-4290-9d5f-73d6e35627cb.png)

Development view shows the system from the developer's perspective and is related to software management. It is also known as the Implementation view, primarily using the UML component diagram or package diagram.

**Process View**

![image](https://user-images.githubusercontent.com/68338919/160618542-e68506a1-5963-4d50-870c-3077214fd470.png)


Process View addresses the dynamic aspects of the system and focuses on the runtime behavior of the system, such as processing of the system and interactions between components. It covers concurrency, distribution, integration, performance, and scalability, and can be expressed in either Activity Diagram or Sequence Diagram.
 
**Use Case **

![image](https://user-images.githubusercontent.com/68338919/160618703-da612e4c-7b92-4b06-9d44-6da4c2aee8b8.png)

Actors:<br>
User - Users are divided into general users and animal expert users.<br>
Abandoned animal API - It provides information about abandoned animals.<br>
Authentication system: It authenticates user's identity.

Sign up:<br>
It allows only authorized users to use pet's tree. When a user requests sign up, the authentication system completes the sign up after authentication.

View user’s post:<br>
Users must log in to see other users' posts. Users can select any post to read it and write comments on it.

Writing a post:<br>
Likewise, users need to log in to write a post. Users can select the category that corresponds to the post and write the post. users can modify it at any time and write comments. For professionals, expert users can select categories that can only be created by experts.

View abandoned animal’s info:<br>
Load and show user-selected information about abandoned animals from abandoned animal API.

### Architectural Patterns
**Model-View-Controller	**

MVC patterns are one of the most commonly used patterns for implementing web applications, consisting of Model that works with system data, View that defines how the data is presented to the user, and Controller that passes the interaction to the model and view.

![image](https://user-images.githubusercontent.com/68338919/160618944-e43d5a32-a343-4007-a2b2-ce55c958eae9.png)

However, in Android applications, the structure of our system, a component called Activity contains both View and Control, making it difficult to separate the two components. Therefore, applying MVC patterns on Android can result in too much code in a single class file, resulting in less readability, Higher View and Model dependency, Making it difficult to maintain and test.
 
![image](https://user-images.githubusercontent.com/68338919/160619087-f182122c-b5da-44aa-9f33-a399e09ebc17.png)

Instead of Android uses MVP (Model-View-Presenter) pattern or MVVM (Model-View-View Model) pattern.

![image](https://user-images.githubusercontent.com/68338919/160620533-871964ff-4acc-48f7-9891-904da3f5a3c1.png)

The MVP pattern in Android places a Presenter between View and Model instead of the Controller. It is only possible to interact through Presenter to address the high level of integration between View and Model. However, MVP pattern has a 1:1 relationship between View and Presenter, which poses a problem of high dependency between the two components.

The MVVM pattern in Android is a form in which the ViewModel requests data processing from the Model when a user request comes in through the View, and the View observes the ViewModel and reflects it to the View when the data changes. ViewModel (a role similar to Controller in MVC and Presenter in MVP) can be seen as a pattern that completely solves the dependency problem of existing patterns because it does not know View.

However, despite these alternative patterns, since the temporal overhead is too large to learn and apply these patterns immediately, we will be applied MVC patterns that are simple to apply and good to apply Agile methods to our system.

**Layered Architecture**
 
![image](https://user-images.githubusercontent.com/68338919/160620605-1d4f17a3-bab4-4c1b-8e9a-182680306762.png)

The layered architecture is useful when there are a lot of sub-systems, and our system does not have a lot of sub-systems, so it would be better to use a different pattern.

**Repository**

In an android environment, the structure below is mainly composed.
 
![image](https://user-images.githubusercontent.com/68338919/160620692-d153334a-0714-4c5f-bfd2-47edb78f8646.png)

Repository is a class or component that encapsulates the logic required to access a data source. if we use repository architectural, decouples the application from the data sources and provides data from multiple sources (DB, API) without users being concerned about this.










**Client – Server**

![image](https://user-images.githubusercontent.com/68338919/160620757-15cbf677-626b-4081-8a28-7ba4d8e77f56.png)

The server-client pattern is one of the best patterns for implementing our software. Many clients can access the Internet through applications and receive data from the servers we provide.

**Pipe and Filter**
Pipe and filter patterns separate each step of the procedure in the data stream into a component called filter and transmit data over a pipe.

![image](https://user-images.githubusercontent.com/68338919/160620792-699e23e1-e55d-4bc1-a169-6fda9b2f727e.png)

It is mainly used in data processing applications, such as most batch and transaction-based, where inputs are processed in separate steps. Filter is easy to expand because it is reusable and easy to add new Filter. These filters can also be relocated to create a variety of data flows. It is mainly used for data conversion, buffering, and synchronization. A typical software that uses this pattern is UNIX Shell. However, it is difficult to change the data type dynamically because the type of data sent and received in the data stream is pre-determined, and there is a disadvantage that the performance of one filter can affect the overall process efficiency. This disadvantage exists, making it difficult to use in a system that interacts with users like our system.

# Validation (Test and Evaluation)
The Unit test used ‘Junit’ to test the read/write function of the bulletin board. Since community bulletin boards are one of the most important core features of our app, we have developed them with great care since the beginning of development. The information needed to access the bulletin board was tested for proper recall, and refactoring was carried out to retrieve the post as quickly as possible, eliminating unnecessary variables and functions. Finally, it took 0.2 seconds to load the entire post and 0.2 seconds to upload the post, so it was implemented so that it would not disturb with users' use.<br>
It also tested for normal communication with the Abandoned Animal API. Firebase communication used on the bulletin board was not difficult to complete because it was used during the mobile programming class project, but it was difficult to develop because it was the first time to import data from a public data portal. So we needed a test code that could load data separately and check what data was available. The Android Studio offering, "Junit", was well suited for API loading tests because it was easy to write simple test codes and could be reused as they were. Based on this, the search for abandoned animals is completed, which takes an average of 0.3 seconds, but will vary depending on the user's network status.

UI tests used Espresso to verify that the post was displayed on the screen as intended. First of all, when displaying a list of posts, we checked if the most recent posts were displayed at the top, and compared the title and content entered when writing the posts to appear the same in detail. As a result, we was confident that the UI system was working properly.
And when user logged in, I checked if the user's information was displayed properly. If you enter the information of the account you want to log in, the test code will check if you have loaded the account information well. The account information identified here is the nickname and the type of user (general, expert, administrator).

Component Test used AVD, a virtual device provided by Android Studios. Each system component was separated through the navigation menu, allowing intuitive testing. The tested components were divided into four categories: login, community bulletin board, search for abandoned animals, and expert authentication. Since the components were developed and tested according to the roles of the team members, the test was completed without any conflicts.
Interactions between components were also tested. It mainly checked that transaction and communication between activities were well done, and unnecessarily generated so that there were no remaining activities.

System testing eventually confirmed that all features of the application were doing well without problems in a real device environment, rather than a virtual device. Because each team member had a different smartphone model, we were able to actually drive it on various types of devices and confirmed that it worked well on everyone's. One unfortunate thing is that it would have been nice to be tested on more devices (mainly old ones).

Performance Test utilized the performance tools provided by Firebase. It takes an average of 0.5 seconds to launch an app and 0.3 seconds to search for abandoned animals. In addition, system performance checked response time and hardware resource consumption using the profiler of Android Studio, and was able to create applications that were light enough to use low-spec AVDs.
 
# Glossary
|Terms|Description|
|-----|-----------|
Junit|Unit testing framework for the Java programming language.
API|Application Programming Interface. It defines interactions between multiple software applications or mixed hardware-software intermediaries.
Esspresso|An open source testing framework launched by Google which provides an API that allows creating user interface tests to simulate user interactions in an Android application
Public data portal|An integrated window that provides public data created or acquired and managed by public institutions in one place.
Firebase|Firebase is a platform for developing web applications and mobile applications

