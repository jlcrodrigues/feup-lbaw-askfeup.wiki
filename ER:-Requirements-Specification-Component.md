The project's goal is to provide a free and easy-to-use space online where people can not only ask questions but answer and interact with other people.

# A1: Ask FEUP

The main goal of the project is to develop a web-based system where people can ask, answer and look for different questions regarding a variety of subjects.

The web contains a lot of information, but sometimes it's hard to find an answer to the question you want to ask. By presenting a space where users can ask and answer questions, we are looking to spread information and increase its accessibility. We can achieve this by providing a space for discussion among the users, allowing the delivery of information in a free and collaborative way.

The program has a registration system that keeps track of users and allows for the distinction of permissions between users (e.g. moderator). Any registered user can post and answer questions. Questions are fully interactive, as users are allowed to comment on both the question and the answers. Furthermore, both can be voted by the community and sorted accordingly. This voting system is used to calculate a score for each user, which works as an indicator of the reliability of that person. Authors can also manage different tags so the questions are easier to find. Questions will be presented in an organized matter, to give users ease of use. There is a search system in place that allows users to find specific questions they may have. To further facilitate the experience, it is also possible to filter the questions according to different factors (e.g. topic, tags).

The users of the application can be categorized into the following groups: User, Authenticated user, Author, Moderator, and Administrator. Non-authenticated users may navigate and read questions, but only registered users are allowed to create, edit and interact with those. Authors are given the option to edit or delete their content. On top of that, question authors can also manage tags and choose the correct answer. Moderators can delete the content and edit the tags on a question. Finally, administrators can manage tags.

Moreover, the stakeholder of Ask FEUP will be anyone looking for answers and with an interest to learn, such as students, researchers, professors, and workers.

# A2: Actors and User stories

This artifact contains the specification of the actors and the user stories to show which features should be implemented accordingly to their priorities. It also specifies the technical requirements, business rules, and constraints of the project, providing an idea of ​​how the system works.

# 1. Actors

For the Ask FEUP system, actors are represented in Figure 1 and described in Table 1.

<div>

![](uploads/fbfec8182d7f38e3cf95c31dde4b8e24/Screenshot_2022-10-02_at_23.17.43.png)

</div>Figure 1. Ask FEUP Actors.

| Identifier | Description |
|------------|-------------|
| User | A generic user that has access to public information and searches for specific questions on the website. |
| Visitor | An unauthenticated user can register himself (sign up or sign in) in the system other than to see all kinds of questions or answers, although can not with them. |
| Authenticated User | Authenticated users that can ask, interact and follow questions, view their own feed and follow tags. |
| Question Author | Authenticated user who created the question. They are able to edit their question's tags and mark an answer as correct. |
| Answer Author | Authenticated user who posts an answer to a question. |
| Comment Author | Authenticated user who posts a comment for a question. |
| Moderator | Authenticated user that is responsible for some specific supervisory and moderation functions. |
| Administrator | Moderator that is able to manage tags. |

Table 1. Ask FEUP Actors description.

# 2. User Stories

For the Ask FEUP system, consider the user stories that are presented in the following sections.

#### 2.1. User
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US101 | View Top Questions | High | As a User, I want to see the Top Questions, so that I can inform myself about the most important topics in discussion on the platform on that day. |
| US102 | Browse Questions | High | As a User, I want to browse questions, so that I can develop more ideas to answer my doubts and increase my knowledge. |
| US103 | View Recent Questions | Medium | As a User I want to see the recent questions, to have access to the queries chronologically. |
| US104 | Browse Questions by Tags | Medium | As a User, I want to browse questions by tags, so that I can find answers to my doubts more quickly. |
| US105 | View Question Details | Medium | As a User, I want to see question details like author, date and answers, so that I can choose the best approach for my doubt. |
| US106 | View User Profiles | Medium | As a User, I want to see the user profiles, so that I can cross-filter answers and profiles in order to choose the best ones to help me with my questions. |
| US107 | Search | Medium | As a User, I want to search the questions. |

Table 2. User user stories.

#### 2.2. Visitor
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US201 | Sign-in | High | As a Visitor, I want to authenticate into the system, so that I can interact with the posts. |
| US202 | Sign-up | High | As a Visitor, I want to register myself into the system, so that I can authenticate myself into the system. |
| US203 | OAuth Google Identity Platform Sign-up | Low | As a Visitor, I want to register a new account linked to my Google account, so that I do not need to create a new account to use the platform. |
| US204 | OAuth Google Identity Platform Sign-in | Low | As a Visitor, I want to sign in through my Google account, so that I can authenticate myself into the system. |

Table 3. Visitor user stories.

#### 2.3. Authenticated User
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US301 | View Personal Feed | High | As an Authenticated User, I want to see my personal feed, so that I can expand my knowledge and engage more with the community. |
| US302 | Post Question | High | As an Authenticated User, I want to post questions, so that I can receive help with my questions. |
| US303 | Post Answer | High | As an Authenticated User, I want to be able to post answers, so that I can help the community and increase my score. |
| US304 | View My Questions | High | As an Authenticated User, I want to see my questions, so that I can access them more quickly to see the answers. |
| US305 | View My Answers | High | As an Authenticated User, I want to see my answers, so that I can see my evolution and correct it if necessary. |
| US306 | Vote on Questions | Medium | As an Authenticated User, I want to vote on questions, so that I can help the community to show the most relevant ones. |
| US307 | Vote on Answers | Medium | As an Authenticated User, I want to vote on answers, so that I can help the community to show the best approach. |
| US308 | Comment on Questions | Medium | As an Authenticated User, I want to comment on questions, so that I can ask for reformulation if it is not understandable. |
| US309 | Comment on Answers | Medium | As an Authenticated User, I want to comment on answers, so that I can thank for the answer or correct those that are wrong. |
| US310 | Follow Question | Medium | As an Authenticated User, I want to follow questions, so that I can receive notifications regarding specific question answers. |
| US311 | Follow Tags | Medium | As an Authenticated User, I want to follow tags, so that I can see news about specific topics. |
| US312 | Logout | Medium | As an Authenticated User, I want to log out, so that I can become an unregistered user or change the authenticated user. |
| US313 | View/Edit own Profile | Medium | As an Authenticated User, I want to view or edit my profile, so that I can view or change my user details. |
| US314 | Report Content | Low | As an Authenticated User, I want to report content, so that I can help the community to eliminate malicious topics or comments. |
| US315 | Support User Badges | Low | As an Authenticated User, I want to support user badges, so that I can support other users to grow in the community. |
| US316 | Badge Award | Low | As an Authenticated User, I want to receive a notification, so that I can know I was awarded a badge. |

Table 4. Authenticated User user stories.

#### 2.4. Question Author
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US401 | Edit Question | High | As a Question Author, I want to edit questions, so that I can edit the content and correct errors. |
| US402 | Delete Question | High | As a Question Author, I want to delete questions, so that I can remove questions that are no longer relevant. |
| US403 | Edit Question Tags | Medium | As a Question Author, I want to edit question tags, so that I can make tags match more accurately the question. |
| US404 | Mark Answer as Correct | Medium | As a Question Author, I want to mark an answer as correct, so that I can express I have found the right answer to my question. |
| US405 | Answer to Question | Medium | As a Question Author, I want to receive a notification, so that I can know when an Authenticated User posted an answer to my question. |

Table 5. Question Author user stories.

#### 2.5. Answer Author
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US501 | Edit Answer | High | As an Answer Author, I want to edit answers, so that I can edit the content and correct errors. |
| US502 | Delete Answer | High | As an Answer Author, I want to delete answers, so that I can remove answers that are no longer relevant. |
| US503 | Vote on Answer | Medium | As an Answer Author, I want to receive a notification, so that I can know someone voted on my answer. |

Table 6. Answer Author user stories.

#### 2.6. Comment Author
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US601 | Edit Comment | Medium | As a Comment Author, I want to edit comments, so that I can edit the content and correct errors. |
| US602 | Delete Comment | Medium | As a Comment Author, I want to delete comments, so that I can remove comments that are no longer relevant. |
| US603 | Vote on Content | Medium | As a Comment Author, I want to receive a notification, so that I can know someone voted on my comment. |

Table 7. Comment Author user stories.

#### 2.7. Moderator
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US701 | Delete Content | Medium | As a Moderator, I want to delete content, so that I can remove inappropriate questions and answers. |
| US702 | Edit Question Tags | Medium | As a Moderator, I want to edit question tags, so that I can make tags match accurately the question. |
| US703 | Manage Content Reports | Low | As a Moderator, I want to manage content reports, so that I can decide what to do with them. |

Table 8. Moderator user stories.

#### 2.8. Administrator
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US801 | Manage Tags | Medium | As an Administrator, I want to be able to manage tags, so that I can create/remove tags to be used in questions. |

Table 9. Administrator user stories.

# 3. Supplementary Requirements

#### 3.1. Business rules
| Identifier | Name | Description |
|------------|------|-------------|
| BR01 | Administrators | Administrators are participating members of the community (i.e. they can post or vote on questions or answers). |
| BR02 | Edited Content | Questions and answers edited after being posted should have a clear indication of the editions. |
| BR03 | User Badges | User badges are dependent on the likes and dislikes received on the user's questions and answers, and also on actions made by them (the first question, first answer, etc). |
| BR04 | Deleted User | When a user is deleted, his content remains untouched, but the user is replaced as a "ghost". |
| BR05 | Manage Own Post | The authenticated users <span dir="">are able to vote, comment, and review their own stories and answers</span>. |
| BR06 | Dates | Final dates must be later than the other ones. For example, the last edition of an answer must be later than the previous one. |
| BR07 | Calculated attributes | The number of views, votes, answers, and supports of a badge should be calculated. |

Table 10. Ask FEUP business rules.

#### 3.2. Technical requirements
| Identifier | Name | Description |
|------------|------|-------------|
| TR01 | Availability | The system must be available 99% of the time. |
| TR02 | Accessibility | The system must ensure that it is suitable for any browser. |
| **TR03** | **Usability** | **The system should be simple and easy to understand and use. The Ask FEUP system is designed to be used by any user in a context that makes it intuitive, regardless of age or technical experience, thus no prior knowledge will be required.** |
| TR04 | Performance | The system should have the fastest achievable response time, so the time spent in-between pages is minimal ultimately making the experience the most dynamic possible. |
| TR05 | Portability | The server-side system should work across multiple platforms (Linux, Mac OS, etc). |
| TR06 | Database | PostgreSQL with a version of 11 or higher must be used. |
| **TR07** | **Security** | **The system should ensure the protection of information in relation to unauthenticated and low permission users. Specific users must be able to access specific information. This is extremely important, to distinguish each user hierarchy and increase the user's trust in the system.** |
| **TR08** | **Robustness** | **The system must keep running despite having some sporadic runtime errors so that users can keep an enjoyable experience without confusion or stress. This is extremely important because it increases the reliability of the system.** |
| TR09 | Scalability | The system must guarantee that continues working regardless of the growth of the number of users, questions or answers. |
| TR10 | Ethics | The system must respect and protect the personal information of the users and their usage data. The system must be forbidden to share this information <span dir="">without full acknowledgment and permission from its owner</span>. |
| TR11 | Web application | The system should be implemented as a web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP). |
| TR12 | Accessibility | The system must ensure that is accessible in any place in the world. |

Table 11. Ask FEUP technical requirements.

#### 3.3. Restrictions
| Identifier | Name | Description |
|------------|------|-------------|
| C01 | Deadline | The system should be ready at the end of the semester. |
| C02 | Development | The system must be developed according to the structure and templates the professors provide. |

Table 12. Ask FEUP project restrictions.

# A3: Information Architecture

The main goal of this artifact is to provide a visual overview of the architecture of the system pages and how they are interconnected. Other than that, it allows an easy understanding of how the layout of core pages is structured, content, design and features.

# 1. Sitemap

The following image is an overview of the architecture of the system pages. It helps to understand how pages are synchronized.

![sitemap_lbaw_1\_](uploads/32c740df6225022a2ceca85dc53538e0/sitemap_lbaw_1\_.png) Figure 2. Architecture pages

# 2. Wireframes

The following images are the most relevant pages of the system. These images provide a visual idea of the "Top Questions" page and the "Personal Profile" page.

#### US.101: View Top Questions

![Screenshot_2022-09-30_at_22.47.44](uploads/1bc582335bfbf630af7e75ae955194c8/Screenshot_2022-09-30_at_22.47.44.png) Figure 3. Top questions page for any kind of user

#### Content

1. <span dir="">Menu on the header where are included users' notifications, achievements, logout, user profile, etc, in a button format.</span>
2. <span dir="">Menu bar on the left side that directs the user to pages that cover the respective topics in a general way: all questions, all tags, and all users are shown.</span>
3. <span dir="">Buttons for helping the user to see the most relevant questions for him.</span>
4. <span dir="">Trending topics on the right side are composed of the most interactive tags accordingly to the number of views, votes, and answers until the present moment.</span>
5. <span dir="">The most relevant questions are filtered and sorted by the user, also composed by their number of votes, views, and answers, and by their associated tags and author.</span>

#### US.201: View Personal Feed

![Screenshot_2022-09-30_at_22.47.14](uploads/1bc582335bfbf630af7e75ae955194c8/Screenshot%202022-09-30%20at%2022.47.14.png) Figure 4. Personal profile for authenticated users

#### Content

1. <span dir="">Search bar for keywords/labels which bring the most relevant questions and answers. It is different for each page where the search is done. For example, in the case above, it would bring questions and answers correlated with the user profile, like the user's responses.</span>
2. <span dir="">Menu bar on the left side with buttons that sends the users to their history for each topic.</span>
3. <span dir="">Summary of all topics of the menu on the left side.</span>
4. <span dir="">Button to edit personal informations, such as name, address, username, etc.</span>

# Revision history

Changes made to the first submission:

1. BR07 added in the business rules section.

# 

GROUP2221, 26/09/2022

* Igor Diniz, up202000162@edu.fe.up.pt
* Isabella Colombarolli, up201902617@edu.fe.up.pt
* José Luís Rodrigues, up202008462@edu.fe.up.pt (Editor)
* Pedro Nunes, up201905396@edu.fe.up.pt