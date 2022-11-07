> The project's goal is to provide a free and easy-to-use space online where people can not only ask questions but answer and interact with other people.

## A7: Web Resources Specification

> Brief presentation of the artefact's goals.

### 1. Overview

> Identify and overview the modules that will be part of the application.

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

OpenAPI specification in YAML format to describe the web application's web resources.

Link to the `a7_openapi.yaml` file in the group's repository.

```yaml
openapi: 3.0.0

...
```

---

## A8: Vertical prototype

> Brief presentation of the artefact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.

| User Story reference | Name | Priority | Description |
|----------------------|------|----------|-------------|
| US01 | Name of the user story | Priority of the user story | Description of the user story |

...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.

> Module M01: Module Name

| Web Resource Reference | URL |
|------------------------|-----|
| R01: Web resource name | URL to access the web resource |

...

> Module M02: Module Name

...

### 2. Prototype

> URL of the prototype plus user credentials necessary to test all features.\
> Link to the prototype source code in the group's git repository.

---

## Revision history

Changes made to the first submission:

---

GROUP2221, 03/10/2022

* Igor Diniz, up202000162@edu.fe.up.pt
* Isabella Colombarolli, up201900162@edu.fe.up.pt
* José Luís Rodrigues, up202008462@edu.fe.up.pt (Editor)
* Pedro Nunes, up201905396@edu.fe.up.pt