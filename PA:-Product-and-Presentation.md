> The project's goal is to provide a free and easy-to-use space online where people can not only ask questions but answer and interact with other people.

## A9: Product

> The main objective of the project was to develop a web-based system where people can ask, answer and search different questions on a variety of subjects.   

### 1. Installation

> Link to the release with the final version of the source code in the group's Git repository:
[https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/releases/PA](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2221/-/releases/PA) <br>
  
> Full Docker command to start the image: `sudo docker run -it -p 8000:80 --name=lbaw2221 -e DB_DATABASE="lbaw2221" -e DB_SCHEMA="lbaw2221" -e DB_USERNAME="lbaw2221" -e DB_PASSWORD="bQXZmWEI" git.fe.up.pt:5050/lbaw/lbaw2223/lbaw22`

### 2. Usage

> URL to the product: [http://lbaw2221.lbaw.fe.up.pt ](http://lbaw2221.lbaw.fe.up.pt ) 

#### 2.1. Administration Credentials

> Administration URL: URL  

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

> Include reference to all the libraries and frameworks used in the product.  
> Include library name and reference, description of the use, and link to the example where it's used in the product.  

#### 9.2 User Stories

> This subsection should include all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below. 
>
> If there are new user stories, also include them in this table. 
> The owner of the user story should have the name in **bold**.
> This table should be updated when a user story is completed and another one started. 

| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | -|
| US101 | View Top Questions | Static Pages | High | José Luís Rodrigues | 100% |
| US102 | Browse Questions | Search | High | Pedro Nunes| 100% |
| US201 | Sign-in | High | Authentication | José Luís Rodrigues| 100%|
| US202 | Sign-up | High | Authentication | José Luís Rodrigues | 100%|
| US301 | View Personal Feed | Search | High | José Luís Rodrigues | 100% |
| US302 | Post Question | High | Question | Pedro Nunes | 100% |
| US303 | Post Answer | High | Question |  José Luís Rodrigues | 100% |
| US304 | View My Questions | Question | High | Igor Diniz | 100% |
| US305 | View My Answers | Question| High | Igor Diniz | 100% |
| US401 | Edit Question | Question | High | Isabella Colombarolli | 100% |
| US402 | Delete Question | Question | High | Pedro Nunes | 100% |
| US501 | Edit Answer | Question | High |Isabella Colombarolli| 100%|
| US502 | Delete Answer | Question | High | José Luís Rodrigues| 100% |
| US103 | View Recent Questions | Static Pages | Medium | José Luís Rodrigues | 100% |
| US104 | Browse Questions by Tags | Search | Medium | José Luís Rodrigues | 100% |
| US105 | View Question Details | Question | Medium | Isabella Colombarolli | 100% |
| US106 | View User Profiles | Profile | Medium | José Luís Rodrigues | 100% |
| US107 | Search | Medium | Search | Pedro Nunes | 100% |
| US306 | Vote on Questions | Question | Medium | Pedro Nunes e Isabella Colombarolli | 100% |
| US307 | Vote on Answers | Question | Medium | Pedro Nunes e Isabella Colombarolli | 100% |
| US308 | Comment on Questions | Question | Medium | Isabella Colombarolli | 100% |
| US309 | Comment on Answers | Question | Medium | Isabella Colombarolli | 100% |
| US310 | Follow Question | Question | Medium | José Luís Rodrigues | 100% |
| US311 | Follow Tags | Tags | Medium | José Luís Rodrigues | 100% |
| US312 | Logout | Medium | Authentication | José Luís Rodrigues | 100% |
| US313 | View/Edit own Profile | Medium | Profile | Igor Diniz | 100% |
| US403 | Edit Question Tags | Medium | Tags | Pedro Nunes | 100% |
| US404 | Mark Answer as Correct | Medium | Question | Pedro Nunes | 100% |
| US405 | Answer to Question | Medium | Question | José Luís Rodrigues | 100% |
| US503 | Vote on Answer | Medium | Question | Pedro Nunes e Isabella | 100% |
| US601 | Edit Comment | Medium | Question | Isabella Colombarolli | 100% |
| US602 | Delete Comment | Medium | Question | Isabella Colombarolli | 100% |
| US603 | Vote on Content | Medium | Notification | Igor Diniz | 100% |
| US701 | Delete Content | Medium | Question | Igor, Isabella, Luis e Pedro | 100% |
| US801 | Manage Tags | Medium | Tags | José Luís Rodrigues | 100% |
| US203 | OAuth Google Identity Platform Sign-up | Low | Authentication | José Luís Rodrigues | 100% |
| US204 | OAuth Google Identity Platform Sign-in | Low | Authentication | José Luís Rodrigues | 100% |
| US314 | Report Content | Low |  Report | José Luís Rodrigues | 100% |
| US315 | Support User Badges | Low | Profile | José Luís Rodrigues | 100% |
| US316 | Badge Award | Low | Notification | Igor Diniz | 100% |


---


## A10: Presentation
 
> This artifact corresponds to the presentation of the product.

### 1. Product presentation

> Brief presentation of the product and its main features (2 paragraphs max).  
>
> URL to the product: http://lbawYYgg.lbaw.fe.up.pt  
>
> Slides used during the presentation should be added, as a PDF file, to the group's repository and linked to here.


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
