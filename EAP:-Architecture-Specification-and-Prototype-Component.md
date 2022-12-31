> The project's goal is to provide a free and easy-to-use space online where people can not only ask questions but answer and interact with other people.

## A7: Web Resources Specification

This artifact presents an overview of the web application modules, as well as a description of the permissions in used. It can better be accessed through the provided YAML, which satisfies the OpenApi standard.

### 1. Overview

> This section is an overview of the web application modules. Each of them is represented and described in the table below.

| Module | Description |
|--------|-------------|
| M01: Authentication | <span dir="">Web resources associated with the </span>sign-in<span dir="">, s</span>ign-<span dir="">up, log-out, and notification visualization.</span> |
| M02: Profile and User Settings | <span dir="">Web resources associated with the user profile: their personal information and posts (questions, answers, and comments</span>). |
| M03: Search | <span dir="">Web resources associated with the search page, looking for questions, answers, and tags</span>. |
| M04: Questions | <span dir="">Web resources associated with searching, filtering, and posting questions, answers, and comments</span> |
| M05: Reports | <span dir="">Web resources associated with the management of users, questions, and tags</span>. |
| M06: <span dir="">User Administration and Static pages</span> | <span dir="">Web resources associated with user management, specifically: view and search users, view and change user information and delete user accounts. Web resources with static content are associated with this module: dashboard, about, contact and faq.</span> |

### 2. Permissions

> Define the permissions used by each module, necessary to access its data and features.

<table>
<tr>
<td>

<div>

**PUB**

</div></td>
<td>

<div>Public</div></td>
<td>

<div>Unregistered users.</div></td>
</tr>
<tr>
<td>

<div>

**USR**

</div></td>
<td>

<div>User</div></td>
<td>

<div>Authenticated users.</div></td>
</tr>
<tr>
<td>

<div>

**OWN**

</div></td>
<td>

<div>Owner</div></td>
<td>

<div>Users that are owners of their profiles and posts (e.g questions, answers and comments).</div></td>
</tr>
<tr>
<td>

<div>

**ADM**

</div></td>
<td>

<div>Administrator</div></td>
<td>

<div>

<span dir="">System</span> administrators.

</div></td>
</tr>
<tr>
<td>

<div>

**MOD**

</div></td>
<td>

<div>Moderators</div></td>
<td>

<div>

<span dir="">System</span> moderators.

</div></td>
</tr>
</table>

### 3. OpenAPI Specification

The OpenAPI specification can be accessed [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/blob/develop/a7_openAPI.yml).

## A8: Vertical prototype

The goal of this artifact is to develop basic knowledge and implement an elementary set of features to get familiar with both the product and the technologies used.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.

| User Story reference | Name | Priority | Description |
|----------------------|------|----------|-------------|
| US101 | View Top Questions | High | As a User, I want to see the Top Questions, so that I can inform myself about the most important topics in discussion on the platform on that day. |
| US102 | Browse Questions | High | As a User, I want to browse questions, so that I can develop more ideas to answer my doubts and increase my knowledge. |
| US201 | Sign-in | High | As a Visitor, I want to authenticate into the system, so that I can interact with the posts. |
| US202 | Sign-up | High | As a Visitor, I want to register myself into the system, so that I can authenticate myself into the system. |
| US301 | View Personal Feed | High | As an Authenticated User, I want to see my personal feed, so that I can expand my knowledge and engage more with the community. |
| US302 | Post Question | High | As an Authenticated User, I want to post questions, so that I can receive help with my questions. |
| US303 | Post Answer | High | As an Authenticated User, I want to be able to post answers, so that I can help the community and increase my score. |
| US304 | View My Questions | High | As an Authenticated User, I want to see my questions, so that I can access them more quickly to see the answers. |
| US305 | View My Answers | High | As an Authenticated User, I want to see my answers, so that I can see my evolution and correct it if necessary. |
| US401 | Edit Question | High | As a Question Author, I want to edit questions, so that I can edit the content and correct errors. |
| US402 | Delete Question | High | As a Question Author, I want to delete questions, so that I can remove questions that are no longer relevant. |
| US501 | Edit Answer | High | As an Answer Author, I want to edit answers, so that I can edit the content and correct errors. |
| US502 | Delete Answer | High | As an Answer Author, I want to delete answers, so that I can remove answers that are no longer relevant. |
| US103 | View Recent Questions | Medium | As a User I want to see the recent questions, to have access to the queries chronologically. |
| US105 | View Question Details | Medium | As a User, I want to see question details like author, date and answers, so that I can choose the best approach for my doubt. |
| US106 | View User Profiles | Medium | As a User, I want to see the user profiles, so that I can cross-filter answers and profiles in order to choose the best ones to help me with my questions. |
| US107 | Search | Medium | As a User, I want to search the questions. |
| US312 | Logout | Medium | As an Authenticated User, I want to log out, so that I can become an unregistered user or change the authenticated user. |
| US313 | View/Edit own Profile | Medium | As an Authenticated User, I want to view or edit my profile, so that I can view or change my user details. |
| US405 | Answer to Question | Medium | As a Question Author, I want to receive a notification, so that I can know when an Authenticated User posted an answer to my question. |
| US701 | Delete Content | Medium | As a Moderator, I want to delete content, so that I can remove inappropriate questions and answers. |


#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.

> Module M01: Authentication

| Web Resource Reference | URL |
|------------------------|-----|
| R101: Login Form | GET /login|
| R102: Login Action | POST /login |
| R103: Logout Action | GET /logout |
| R104: Register Form | GET /register |
| R105: Register Action | POST /register |

> Module M02: Profile and User Settings

| Web Resource Reference | URL |
|------------------------|-----|
| R201: User Settings | GET /settings |
| R202: User Page | GET /users/{id}|
| R203: Settings API | POST /api/settings |


> Module M03: Search

| Web Resource Reference | URL |
|------------------------|-----|
| R301: User Search Page | GET /users |
| R302: API User Search Page | GET /api/users/ |
| R303: Browser | GET /browse |
| R304: API Browser | GET /api/browse |

> Module M04: Questions

| Web Resource Reference | URL |
|------------------------|-----|
| R401: Question Add Form | POST /question/create |
| R402: Show Question | GET /question/{id} |
| R403: Create Question API | POST /api/question/ |
| R404: Question Edit Form | GET /question/{id}/edit |
| R405: Update Question | POST /api/question/update/{id} |
| R406: Delete Question | DELETE /api/question/{id} |
| R407: Add Answer | POST /api/answer/{id} |
| R408: Answer Edit Form | GET /api/answer/edit/{id} |
| R409: Update Answer | POST /api/answer/update/{id} |
| R410: Delete Answer | DELETE /api/answer/delete/{id} |


> Module M06: User Administration and Static pages

| Web Resource Reference | URL |
|------------------------|-----|
| R601: Home Page | GET / |
| R602: Feed | GET /feed |
| R603: User Home Page | GET /users |


### 2. Prototype

The prototype can be accessed at [http://lbaw2221.lbaw.fe.up.pt/](http://lbaw2221.lbaw.fe.up.pt/).

#### Credentials
```
admin: jimmy@gmail.com
moderator: david@gmail.com
user: linus@gmail.com

The password for all users is lbaw;2221
```
---

## Revision history

Changes made to the first submission:

---

GROUP2221, 22/11/2022

* Igor Diniz, up202000162@edu.fe.up.pt
* Isabella Colombarolli, up201902617@edu.fe.up.pt
* José Luís Rodrigues, up202008462@edu.fe.up.pt (Editor)
* Pedro Nunes, up201905396@edu.fe.up.pt