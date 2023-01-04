The project's goal is to provide a free and easy-to-use space online where people can not only ask questions but answer and interact with other people.

## A9: Product

The main objective of the project was to develop a web-based system where people can ask, answer and search different questions on a variety of subjects.   

### 1. Installation

Link to the release with the final version of the source code in the group's Git repository:
[https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/releases/PA](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/releases/PA) <br>
  
Full Docker command to start the image: `sudo docker run -it -p 8000:80 --name=lbaw2221 -e DB_DATABASE="lbaw2221" -e DB_SCHEMA="lbaw2221" -e DB_USERNAME="lbaw2221" -e DB_PASSWORD="bQXZmWEI" git.fe.up.pt:5050/lbaw/lbaw2223/lbaw2221`

### 2. Usage

URL to the product: [http://lbaw2221.lbaw.fe.up.pt ](http://lbaw2221.lbaw.fe.up.pt ) 

#### 2.1. Administration Credentials

| Username | Password |
| -------- | -------- |
|jimmy@gmail.com| lbaw;2221 |


#### 2.2. User Credentials

| Type          | Username  | Password |
| ------------- | --------- | -------- |
| basic account | linus@gmail.com    | lbaw;2221 |
| moderator   | david@gmail.com    | lbaw;2221  |

### 3. Application Help

Help was provided by placing suggestions and placeholders on forums. See Create Question as an example.
Furthermore, we also provided helpful error messages for when something went wrong.

### 4. Input Validation

Input data was first validated client side. This was done by verifying using javascript or providing restrictions on form elements. Furthermore, we also validated incoming requested by using `$request->validator()` function.

### 5. Check Accessibility and Usability

[Accessibility](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/blob/develop/docs/accessibility.pdf): 15/18
[Usability](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/blob/develop/docs/ux.pdf): 25/28

### 6. HTML & CSS Validation

To validate HTML we used the question page as most pages follow the same idea. The results can be found [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/blob/develop/docs/html.pdf).

The [CSS validation](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/blob/develop/docs/css.pdf) gave us zero errors.

### 7. Revisions to the Project

- During development, we realized our design was lacking a way to support a working voting system. Thus we had to create three different relationships for saving our votes.

### 8. Web Resources Specification

The OpenAPI specification can be accessed [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/blob/main/a9_openapi.yml).

### 9. Implementation Details

#### 9.1. Libraries Used

Laravel Socialite for Google OAuth
Carbon for date parsing
MailTrap for emails  

#### 9.2 User Stories

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | -|
| US301 | View Personal Feed | Search | High | José Luís Rodrigues | 100% |
| US201 | Sign-in |  Authentication|High  | José Luís Rodrigues| 100%|
| US202 | Sign-up |  Authentication| High |  José Luís Rodrigues | 100%|
| US312 | Logout |  Authentication| Medium | José Luís Rodrigues | 100% |
| US105 | View Question Details | Question | Medium | Isabella Colombarolli | 100% |
| US303 | Post Answer | Question| High  |  José Luís Rodrigues | 100% |
| US106 | View User Profiles | Profile | Medium | José Luís Rodrigues | 100% |
| US302 | Post Question |  Question | High  | Pedro Nunes | 100% |
| US304 | View My Questions | Question | High | Igor Diniz | 100% |
| US305 | View My Answers | Question| High | Igor Diniz | 100% |
| US313 | View/Edit own Profile | Profile| Medium  | Igor Diniz | 100% |
| US101 | View Top Questions | Static Pages | High | José Luís Rodrigues | 100% |
| US103 | View Recent Questions | Static Pages | Medium | José Luís Rodrigues | 100% |
| US108 |Search for users | Search |  Medium | José Luís Rodrigues | 100% |
| US107 | Search |  Search |Medium | Pedro Nunes | 100% |
| US405 | Answer to Question | Question |Medium |  José Luís Rodrigues | 100% |
| US502 | Delete Answer | Question | High | José Luís Rodrigues| 100% |
|US109| Improve feed | Static Pages| Medium| José Luís Rodrigues| 100% |
| US402 | Delete Question | Question | High | Pedro Nunes | 100% |
| US102 | Browse Questions | Search | High | Pedro Nunes| 100% |
| US401 | Edit Question | Question | High | Isabella Colombarolli | 100% |
| US501 | Edit Answer | Question | High |Isabella Colombarolli| 100%|
|US110| Tag Page| Tags| Medium| José Luís Rodrigues | 100% |
| US311 | Follow Tags | Tags | Medium | José Luís Rodrigues | 100% |
|US111| Display Comment on Question| Question| Medium| Isabella Colombarolli| 100%|
|US704| Basic Moderation Page| Static Page|Medium| José Luís Rodrigues | 100% |
| US308 | Comment on Questions | Question | Medium | Isabella Colombarolli | 100% |
| US309 | Comment on Answers | Question | Medium | Isabella Colombarolli | 100% |
| US403 | Edit Question Tags | Tags | Medium | Pedro Nunes | 100% |
| US602 | Delete Comment | Question |Medium |  Isabella Colombarolli | 100% |
| US801 | Manage Tags |Tags | Medium |  José Luís Rodrigues | 100% |
| US601 | Edit Comment |Question | Medium |  Isabella Colombarolli | 100% |
| US310 | Follow Question | Question | Medium | José Luís Rodrigues | 100% |
|US802| Block Users| Report| Medium| José Luís Rodrigues | 100% |
| US104 | Browse Questions by Tags | Search | Medium | José Luís Rodrigues | 100% |
| US603 | Vote on Content |Notification | Medium |  Igor Diniz | 100% |
|US803| Delete User Account| Profile|Medium|  Isabella Colombarolli| 100%|
| US306 | Vote on Questions | Question | Medium | **Pedro Nunes** e Isabella Colombarolli | 100% |
| US307 | Vote on Answers | Question | Medium | **Pedro Nunes** e Isabella Colombarolli | 100% |
| US503 | Vote on Comment | Medium | Question | **Pedro Nunes** e Isabella Colombarolli | 100% |
| US404 | Mark Answer as Correct | Medium | Question | Pedro Nunes | 100% |



---


## A10: Presentation


### 1. Product presentation

The program has a registration system that keeps track of users and allows for the distinction of permissions between users (e.g. moderator). Any registered user can post and answer questions. Questions are fully interactive, as users are allowed to comment on both the question and the answers. Furthermore, both can be voted by the community and sorted accordingly. This voting system is used to calculate a score for each user, which works as an indicator of the reliability of that person. Authors can also manage different tags so the questions are easier to find. Questions will be presented in an organized matter, to give users ease of use. There is a search system in place that allows users to find specific questions they may have. To further facilitate the experience, it is also possible to filter the questions according to different factors (e.g. topic, tags).

The users of the application can be categorized into the following groups: User, Authenticated user, Author, Moderator, and Administrator. Non-authenticated users may navigate and read questions, but only registered users are allowed to create, edit and interact with those. Authors are given the option to edit or delete their content. On top of that, question authors can also manage tags and choose the correct answer. Moderators can delete the content and edit the tags on a question. Finally, administrators can manage tags.
<br>

URL to the product: [http://lbaw2221.lbaw.fe.up.pt](http://lbaw2221.lbaw.fe.up.pt ) 

**Slides used during the presentation should be added, as a PDF file, to the group's repository and linked to here.**


### 2. Video presentation


![screenshot](uploads/6db27a49cf04d953026279fa68023eea/screenshot.png)

The video can be found [here](https://drive.google.com/file/d/1AFV1aw0VjcuviAOz6fLnhLjhfjveoYBi/view?usp=sharing).




---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUPYYgg, DD/MM/20YY

* Igor Diniz, [up202000162@edu.fe.up.pt](mailto:up202000162@edu.fe.up.pt)
* Isabella Colombarolli, [up201902617@edu.fe.up.pt](mailto:up201902617@edu.fe.up.pt)
* José Luís Rodrigues, [up202008462@edu.fe.up.pt](mailto:up202008462@edu.fe.up.pt) (Editor)
* Pedro Nunes, [up201905396@edu.fe.up.pt](mailto:up201905396@edu.fe.up.pt)
