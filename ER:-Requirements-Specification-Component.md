Project's goal is to provide a free and easy to use space online, where people can not only ask questions but answer and interact with other people.

# A1: Ask FEUP

The main goal of the project is to develop a web-based system where people can ask, answer and look for different questions regarding a variety of subjects.

The web contains a lot of information, but sometimes it's hard to find an answer to the question you want to ask. By presenting a space where users can ask and answer questions, we are looking to spread information and increase it is ease of access. We can achieve this by providing a space for discussion among the users, allowing the delivery of information in a free and collaborative way.

The program has a registration system that keeps track of users and allows for the distinction of privileges between users (e.g. moderator). Any registered user is able to post and answer to questions. Questions are fully interactive, as users are allowed to comment both the question or the answers. Furthermore, the latter two can be voted by the community and sorted accordingly. This voting system is used to calculate a score for which user, which works as an indicator to the reliability of that person. Authors can also manage different tags so the questions are easier to find. Questions will be presented in an organized matter, in order to give users ease of use. There is a search system in place that allows users to find specific questions they may have. To further facilitate the experience, it is also possible to filter the questions according to different factors (e.g. topic, tags).

The users of the application can be categorized into the following groups: User, Authenticated user, Author, Moderator and Administrator. Non-authenticated users may navigate and read questions, but only registered users are allowed to create, edit and interact with those. Authors are given the option to edit or delete their content. On top of that, question authors can also manage tags and choose a correct answer. Moderators are given the permission to delete content as well as to edit the tags on a question. Finally, administrators have the ability to manage tags.

# A2: Actors and User stories

This artifact contains the specification of the actors and the user stories, serving as agile documentation of the project requirements, in order to show which features should be implemented accordingly to their priorities. It also specifies what are the technical requirements, the business rules and the constraints of the project, bringing an idea regarding to the functioning of the system.

# 1. Actors

For the Ask FEUP system, the actors are represented in Figure 1 and described in Table 1.

![](uploads/3cb138c256a2e433353cb57fced592bd/Screenshot_2022-10-02_at_10.53.05.png)

Figure 1. Ask FEUP Actors.
| Identifier | Description |
|------------|-------------|
| User | Generic user that have access to public information and search for specific questions on the web site |
| Visitor | Unauthenticated user that can register themselves (sign-up or sign-in) in the system. |
| Authenticated User | Authenticated user that can ask their own questions, interact with previous questions, view a personal feed and follow tags and questions. |
| Author | Authenticated user that posted a question, answer or comment and can edit and delete their own post. |
| Question Author | Authenticated user who created the question. These are able to edit their question's tags and mark an answer as correct. |
| Moderator | Authenticated user that is responsible for some specific supervisory and moderation functions. |
| Administrator | Moderator that is able to manage tags. |

Table 1. Ask FEUP Actors description.

# 2. User Stories

For the Ask FEUP system, consider the user stories that are presented in the following sections.

#### 2.1. User
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US101 | View Top Questions | high | As a User, I want to see the Top Questions, so that I can inform myself about the the most important topics in discussion on the platform at that day |
| US102 | Browse Questions | high | As a User, I want to browse questions, so that I can develop more ideas to answer my doubts and to increase my knowledge |
| US103 | View Recent Questions | medium | As a User I want to see the recent questions, to have access to the queries chronologically |
| US104 | Browse Questions by Tags | medium | As a User, I want to browse questions by tags, so that I can find answers for my doubts more quickly |
| US105 | View Question Details | medium | As a User, I want to see question details like author, date and answers, so that I can have choose the best approach for my doubt |
| US106 | View User Profiles | medium | As a User, I want to see the user profiles, so that I can cross-filter answers and profiles in order to choose the best ones to help me in my questions |
| US107 | Search | medium | As a User, I want to search the questions |

Table 2. User user stories.

#### 2.2. Visitor
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US201 | Sign-in | high | As a Visitor, I want to authenticate into the system, so that I can interact with the posts. |
| US202 | Sign-up | high | As a Visitor, I want to register myself into the system, so that I can authenticate myself into the system. |
| US203 | OAuth Google Identity Platform Sign-up | low | As a Visitor, I want to register a new account linked to my Google account, so that I do not need to create a whole new account to use the platform. |
| US204 | OAuth Google Identity Platform Sign-in | low | As a Visitor, I want to sign-in through my Google account, so that I can authenticate myself into the system. |

Table 3. Visitor user stories.

#### 2.3. Authenticated User
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US301 | View Personal Feed | high | As a Authenticated User, I want to see my personal feed, so that I can improve my personal information and also engage more with the community |
| US302 | Post Question | high | As a Authenticated User, I want to post questions, so that I can receive help for my questions |
| US303 | Post Answer | high | As a Authenticated User, i want to post answers, so that I can help the community and increase my score |
| US304 | View My Questions | high | As a Authenticated User, I want to see my questions, so that I can access it more quickly to see the answers |
| US305 | View My Answers | high | As a Authenticated User, I want to see my answers, so that I can see my evolution and correct it if necessary |
| US306 | Vote on Questions | medium | As a Authenticated User, I want to vote on questions, so that I can help the community to show the most relevant |
| US307 | Vote on Answers | medium | As a Authenticated User, I want to vote on answers, so that I can help the community to show the best approach |
| US308 | Comment on Questions | medium | As a Authenticated User, I want to comment on questions, so that I can ask for a reformulating if it is not understandable |
| US309 | Comment on Answers | medium | As a Authenticated User, I want to comment on answers, so that I can thank for the answer or correct those that are wrong |
| US310 | Follow Question | medium | As a Authenticated User, I want to follow questions, so that I can receive notifications regarding specific question answers |
| US311 | Follow Tags | medium | As a Authenticated User, I want to follow tags, so that I can see news about specific topics |
| US312 | Logout | medium | As a Authenticated User, I want to log out, so that I can become an unregistered user or change the authenticated user |
| US313 | View/Edit own Profile | medium | As a Authenticated User, I want to view or edit my own profile, so that I can view or change my user details |
| US314 | Report Content | low | As a Authenticated User, I want to report content, so that I can help the community to eliminate malicious topics or comments |
| US315 | Support User Badges | low | As a Authenticated User, I want to support user badges, so that I can support other users to grow on the community |

Table 4. Authenticated User user stories.

#### 2.4. Author - Question, Answer, Comment
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US401 | Edit Question | high | As a Question Author, I want to edit questions, so that I can edit the content and correct errors |
| US402 | Delete Question | high | As a Question Author, I want to delete questions, so that I can remove questions that are no longer relevant |
| US403 | Edit Answer | high | As a Answer Author, I want to edit answer, so that I can edit the content and correct errors |
| US404 | Delete Answer | high | As a Answer Author, I want to delete answer, so that I can remove answers that are no longer relevant |
| US405 | Edit Comment | medium | As a Comment Author, I want to edit comment, so that I can edit the content and correct errors |
| US406 | Delete Comment | medium | As a Comment Author, I want to delete comment, so that I can remove comments that are no longer relevant |
| US407 | Vote on Content | medium | As a Author, I want to receive a notification, so that I can know someone voted ony my content |
| US408 | Badge Award | low | As a Author, I want to receive a notification, so that I can know I was awarded a badge |

Table 5. Author user stories.

#### 2.5. Question Author
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US501 | Edit Question Tags | medium | As a Question Author, I want to edit question tags, so that I can make tags match more accurately the question |
| US502 | Mark Answer as Correct | medium | As a Question Author, I want to mark an answer as correct, so that I can express I've found the right answer to my question |
| US503 | Answer to Question | medium | As a Question Author, I want to receive a notification, so that I can know when an Authenticated User posted an answer on my question |

Table 6. Question Author user stories.

#### 2.6. Moderator
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US601 | Delete Content | medium | As a Moderator, I want to delete content, so that I can remove inappropriate questions and answers |
| US602 | Edit Question Tags | medium | As a Moderator, I want to edit question tags, so that I can make tags match accurately the question |
| US603 | Manage Content Reports | low | As a Moderator, I want to manage content reports, so that I can decide what to do with them |

Table 7. Moderator user stories.

#### 2.7. Administrator
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US701 | Manage Tags | medium | As a Administrator, I want to be able to manage tags, so that I can create/remove tags to be used in questions |

Table 8. Administrator user stories.

# 3. Supplementary Requirements

#### 3.1. Business rules
| Identifier | Name | Description |
|------------|------|-------------|
| BR101 | Administrators | Administrators are participating members of the community, i.e. can post or vote on questions or answers. |
| BR102 | Edited Content | Questions and answers edited after being posted should have a clear indication of the editions. |
| BR103 | User Badges | User badges are dependent on the likes and dislikes received on his questions and answers, and also on actions made by the user (first question, first answer, etc). |
| BR104 | Deleted User | When a user is deleted, his content remains untouched, but the user is replaced as a "ghost". |

Table 9. Ask FEUP business rules.

#### 3.2. Technical requirements
| Identifier | Name | Description |
|------------|------|-------------|
| TR01 | Availability | The system must be available 99% of the time. |
| TR02 | Accessibility | The system must ensure that it is suitable for any browser. |
| **TR03** | **Usability** | **The system should be simple and easy to understand and use. The Ask FEUP system is designed to be used by any user in a context that makes it intuitive, regardless of the age or technical experience, thus no prior knowledge will be required.** |
| **TR04** | **Performance** | **The system should have the fastest achievable response time, so the time spent in-between pages is minimal ultimately making the experience the most dynamic possible.** |
| TR05 | Portability | The server-side system should work across multiple platforms (Linux, Mac OS, etc.). |
| TR06 | Database | The PostgreSQL database management system must be used, with a version of 11 or higher. |
| TR07 | Security | The system shall protect information from unauthorized access through the use of an authentication and verification system. |
| **TR08** | **Robustness** | **The system must be prepared to handle and continue operating when runtime errors occur. It's of extreme importance that Ask FEUP can keep running despite having some sporadic runtime errors, so that users can keep a enjoyable experience without confusion or stress.** |
| TR09 | Scalability | The system must be prepared to deal with the growth in the number of users and their actions. |
| TR10 | Ethics | The system must respect the ethical principles in software development (for example, personal user details, or usage data, should not be collected nor shared without full acknowledgement and authorization from its owner). |
| TR11 | Web application | The system should be implemented as a web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP). |
| TR12 | Accessibility | The system must ensure that is accessible in any place of the world. |

Table 10. Ask FEUP technical requirements.

#### 3.3. Restrictions
| Identifier | Name | Description |
|------------|------|-------------|
| C01 | Deadline | The system should be ready at the end of the semester. |
| C02 | Development | The system must be developed according to the structure and templates the professors provide. |

Table 11. Ask FEUP project restrictions.

# A3: Information Architecture

The main goal of this artifact is to bring a visual overview of the architecture of the system pages and how they are linked to each other. Other than that, it allows an easy understanding regarding how the core pages are structured in terms of layout, content, design and features.

# 1. Sitemap

The following image is an overview of the architecture of the system pages. It helps to understand how pages are synchronized with each other.

![sitemap_lbaw](uploads/5429cab212b6c49bbffedb1093b769e9/sitemap_lbaw.png) Figure 2. Architecture pages

# 2. Wireframes

The following images are the most relevant pages of the system, and bring a visual idea of the "Top Questions" page and the "Personal Profile" page.

#### US.101: View Top Questions

![Screenshot_2022-09-30_at_22.47.44](uploads/1bc582335bfbf630af7e75ae955194c8/Screenshot_2022-09-30_at_22.47.44.png) Figure 3. Top questions page for any kind of user

#### Content

1. Menu on the header where are included users notifications, achievements, logout, user profile, etc, in a button format.
2. Menu bar on the left side which directs the user for pages where cover the respective topics in a generically way: all questions, all tags, all users are shown.
3. Buttons for helping the user to see the most relevant questions for him.
4. Trending topics on the right side composed by the most interactive tags accordingly to number of views, votes and answers until the present moment.
5. The most relevant questions filtered and sorted by the user, also composed by their number of votes, views, answers, and by their associated tags and author.

#### US.201: View Personal Feed

![Screenshot_2022-09-30_at_22.47.14](uploads/1bc582335bfbf630af7e75ae955194c8/Screenshot%202022-09-30%20at%2022.47.14.png) Figure 4. Personal profile for authenticated users

#### Content

1. Bar search for keywords/labels which bring the most relevant questions and answers. It is different for each page where the search is done. For exemple, in the above case, it would bring questions and answers which are correlated with the user profile, like user's responses.
2. Menu bar on the left side with buttons that sends the users to their history for each topic.
3. Summary of all topics of the menu on left side.
4. Button to edit personal informations, such as name, address, username, etc.

# Revision history

No changes were made yet.

# 

GROUP2221, 26/09/2022

* Igor Diniz, up202000162@edu.fe.up.pt
* Isabella Colombarolli, up201900162@edu.fe.up.pt
* José Luís Rodrigues, up202008462@edu.fe.up.pt (Editor)
* Pedro Nunes, up201905396@edu.fe.up.pt