> Project vision.

## A9: Product

> Brief presentation of the product developed.  

### 1. Installation

> Link to the release with the final version of the source code in the group's Git repository.  
> Include the full Docker command to start the image available at the group's GitLab Container Registry using the production database.  

### 2. Usage

> URL to the product: http://lbawYYgg.lbaw.fe.up.pt  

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

> Describe where help has been implemented, pointing to working examples.  

### 4. Input Validation

> Describe how input data was validated, and provide examples to scenarios using both client-side and server-side validation.  

### 5. Check Accessibility and Usability

> Provide the results of accessibility and usability tests using the following checklists. Include the results as PDF files in the group's repository. Add individual links to those files here.
>
> Accessibility: https://ux.sapo.pt/checklists/acessibilidade/  
> Usability: https://ux.sapo.pt/checklists/usabilidade/  

### 6. HTML & CSS Validation

> Provide the results of the validation of the HTML and CSS code using the following tools. Include the results as PDF files in the group's repository. Add individual links to those files here.
>   
> HTML: https://validator.w3.org/nu/  
> CSS: https://jigsaw.w3.org/css-validator/  

### 7. Revisions to the Project

> Describe the revisions made to the project since the requirements specification stage.  


### 8. Web Resources Specification

> Updated OpenAPI specification in YAML format to describe the final product's web resources.

> Link to the `a9_openapi.yaml` file in the group's repository.


```yaml
openapi: 3.0.0

...
```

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

> Screenshot of the video plus the link to the lbawYYgg.mp4 file.

> - Upload the lbawYYgg.mp4 file to Moodle.
> - The video must not exceed 2 minutes.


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
