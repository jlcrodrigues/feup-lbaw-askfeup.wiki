
Project vision.

# A1: Project Presentation

The main goal of the project is to develop a web-based system where people can ask, answer and look for different questions regarding a variety of subjects.

The web contains a lot of information, but sometimes it's hard to find an answer to the question you want to ask. By presenting a space where users can ask and answer questions, we are looking to spread information and increase it's ease of access. We can achieve this by providing a space for discussion among the users, allowing the delivery of information in a free and collaborative way.

The program has a registration system that keeps track of users and allows for the distinction of privileges between users (e.g. moderator). Any registered user is able to post and answer to questions. Questions are fully interactive, as users are allowed to comment both the question or the answers. Furthermore, the latter two can be voted by the community and sorted accordingly. This voting system is used to calculate a score for which user, which works as an indicator to the reliability of that person. Authors can also manage different tags so the questions are easier to find. Questions will be presented in an organized matter, in order to give users ease of use. There is a search system in place that allows users to find specific questions they may have. To further facilitate the experience, it is also possible to filter the questions according to different factors (e.g. topic, tags).

The users of the application can be categorized into the following groups: User, Authenticated user, Author, Moderator and Administrator. Non-authenticated users may navigate and read questions, but only registered users are allowed to create, edit and interact with those. Authors are given the option to edit or delete their content. On top of that, question authors can also manage tags and choose a correct answer. Moderators are given the permission to delete content as well as to edit the tags on a question. Finally, administrators have the ability to manage tags.

# A2: Actors and User stories

Brief presentation of the artifact goals.

# 1. Actors

![Screenshot_2022-09-27_at_09.10.17](uploads/e6c070b181a7831e8798fd3f28da6f3f/Screenshot_2022-09-27_at_09.10.17.png)# ER: Requirements Specification Component

| Identifier | Description |
|------------|-------------|
| User | Generic user that has access to public information and can register themselves (sign-up) or sign-in in the system. |
| Visitor | Unauthenticated user that can register themselves (sign-up) or sign-in in the system. |
| Authenticated User | Authenticated user that can ask their own questions, interact with previous questions, view a personal feed and follow tags and questions. |
| Author | Authenticated user that posted a question, answer or comment and can edit and delete their own post. |
| Question Author | Authenticated user who created the question. These are able to edit their question's tags and mark an answer as correct. |
| Moderator | Authenticated user that is responsible for some specific supervisory and moderation functions. |
| Notifications |  |
| Administrator | Moderator that is able to manage tags. |
| Google API | External OAuth API that can be used to register or authenticate into the system. |

# 2. User Stories

#### 2.1. User
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US101 | View Top Questions | high | As a User, I want to see the Top Questions, so that I can inform myself about the the most important topics in discussion on the platform at that day |
| US102 | Browse Questions | high | As a User, I want to browse questions, so that I can develop more ideas to answer my doubts and to increase my knowledge |
| US103 | View Recent Questions | medium | As a User I want to see the recent questions, to have access to the queries chronologically |
| US104 | Browse Questions by Tags | medium | As a User, I want to browse questions by tags, so that I can find answers for my doubts more quickly |
| US105 | View Question Details | medium | As a User, I want to see question details like author, date and answers, so that I can have choose the best approach for my doubt |
| US106 | View User Profiles | medium | As a User, I want to see the user profiles, so that I can cross-filter answers and profiles in order to choose the best ones to help me in my questions |

#### 2.2. Visitor
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US201 | Sign-in | high | As a User, I want to authenticate into the system, so that I can interact with the posts. |
| US202 | Sign-up | high | As a User, I want to register myself into the system, so that I can authenticate myself into the system. |
| US203 | OAuth API Sign-up | low | As a User, I want to register a new account linked to my Google account, so that I do not need to create a whole new account to use the platform. |
| US204 | OAuth API Sign-in | low | As a User, I want to sign-in through my Google account, so that I can authenticate myself into the system. |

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
| US308 | Comment on Questions | medium | As a Authenticated User, I want to comment on questions, so that I can ask for a reformulating if it is not understandable  |
| US309 | Comment on Answers | medium | As a Authenticated User, I want to comment on answers, so that I can thank for the answer or correct those that are wrong |
| US310 | Follow Question | medium | As a Authenticated User, I want to follow questions, so that I can receive notifications regarding specific question answers |
| US311 | Follow Tags | medium | As a Authenticated User, I want to follow tags, so that I can see news about specific topics |
| US312 | Report Content | low | As a Authenticated User, I want to report content, so that I can help the community to eliminate malicious topics or comments |
| US313 | Support User Badges | low | As a Authenticated User, I want to support user badges, so that I can support other users to grow on the community |

#### 2.4. Author - Question, Answer, Comment
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US401 | Edit Question | high | As a Question Author, I want to edit questions, so that I can edit the content and correct errors |
| US402 | Delete Question | high | As a Question Author, I want to delete questions, so that I can remove questions that are no longer relevant |
| US403 | Edit Answer | high | As a Answer Author, I want to edit answer, so that I can edit the content and correct errors |
| US404 | Delete Answer | high | As a Answer Author, I want to delete answer, so that I can remove answers that are no longer relevant |
| US405 | Edit Comment | medium | As a Comment Author, I want to edit comment, so that I can edit the content and correct errors |
| US406 | Delete Comment | medium | As a Comment Author, I want to delete comment, so that I can remove comments that are no longer relevant |

#### 2.5. Question Author
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US501 | Edit Question Tags | medium | As a Question Author, I want to edit question tags, so that I can make tags match more accurately the question|
| US502 | Mark Answer as Correct | medium | As a Question Author, I want to mark an answer as correct, so that I can express I've found the right answer to my question |

#### 2.6. Moderator
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US601 | Delete Content | medium | As a Moderator, I want to delete content, so that I can remove inappropriate questions and answers|
| US602 | Edit Question Tags | medium | As a Moderator, I want to edit question tags, so that I can make tags match accurately the question |
| US603 | Manage Content Reports | low | As a Moderator, I want to manage content reports, so that I can decide what to do with them |

#### 2.7. Notifications
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US701 | Answer to Question | medium | As a Notification, I want to notify authenticated users following a question, so that I can make them know a question was answered|
| US702 | Vote on Content | medium | As a Notification, I want to notify authors, so that I can make them know someone upvoted their content |
| US703 | Badge Award | low | As a Notification, I want to notify authors, so that I can make them know they were awarded a badge |

#### 2.8. Administrator
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US801 | Manage Tags | medium | As a Administrator, I want to be able to manage tags, so that I can create/remove tags to be used in questions |

#### 2.9. Google Identity Platform
| Identifier | Name | Priority | Description |
|------------|------|----------|-------------|
| US901 | Sign-in | low | As a Google Identity Platform, I want to receive the authentication data from a registered user, so that I can validate the login data to the user acessing the website|
| US902 | Sign-up | low | As a Google Identity Platform, I want to receive the authentication data from a unregistered user, so that I can registate the user account to the website|

# 3. Supplementary Requirements

Section including business rules, technical requirements, and restrictions.\
For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules
| Identifier | Name | Description |
|------------|------|-------------|
| BR101 | Administrators | Administrators are participating members of the community, i.e. can post or vote on questions or answers.|
| BR102 | Edited Content | Questions and answers edited after being posted should have a clear indication of the editions.|
| BR103 | User Badges | User badges are dependent on the likes and dislikes received on his questions and answers, and also on actions made by the user (first question, first answer, etc).|
#### 3.2. Technical requirements

#### 3.3. Restrictions

# A3: Information Architecture

Brief presentation of the artefact goals.

# 1. Sitemap

Sitemap presenting the overall structure of the web application.\
Each page must be identified in the sitemap.\
Multiple instances of the same page (e.g. student profile in SIGARRA) are presented as page stacks.

# 2. Wireframes

Wireframes for, at least, two main pages of the web application. Do not include trivial use cases.

#### UIxx: Page Name

#### UIxx: Page Name

# Revision history

Changes made to the first submission:

1. Item 1
2. ...

# 

GROUP2221, 26/09/2022

* Igor Diniz, up202000162@edu.fe.up.pt
* Isabella Colombarolli, up201900162@edu.fe.up.pt
* José Luís Rodrigues, up202008462@edu.fe.up.pt
* Pedro Nunes, up201905396@edu.fe.up.pt