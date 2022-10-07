# EBD: Database Specification Component

> The project's goal is to provide a free and easy-to-use space online where people can not only ask questions but answer and interact with other people.

## A4: Conceptual Data Model

> The main goals of this artifact is to develop the UML class diagram, and, during this phase, be able to identify additional business rules.

### 1. Class diagram

> The following image, illustrates the UML class diagram for the Ask FEUP project, and it is able to represent all requirements presented in A2.

![AskFEUP-UML](uploads/7ecf98cb0a4a7d1375f0313ba3bde660/AskFEUP-UML.jpeg)Figure 1. UML Class Diagram

### 2. Additional Business Rules

> The following business rules are not present in the UML class diagram.

* BR03. User badges are dependent on the likes and dislikes received on the user's questions and answers, and also on actions made by them (the first question, first answer, etc).
* BR04. When a user is deleted, his content remains untouched, but the user is replaced as a "ghost".
* BR05. The authenticated users <span dir="">are able to vote, comment, and review their own stories and answers</span>.
* BR07. The number of views, votes, answers, and supports of a badge should be calculated.

---

## A5: Relational Schema, validation and schema refinement

> The main goals of this artifact are to deploy the Relational Model from the UML, to identify the domains and also functional dependencies in relations, so that the schema may be validated.

### 1. Relational Schema

> The following table represents the conversion from an UML Class Diagram to a Relation Model of the Ask FEUP project.

> Relation schemas are specified in the compact notation:
> | Relation reference | Relation Compact Notation |
> |--------------------|---------------------------|
> | R01 | Topic(**topicName**, numViews NN CK numViews >= 0) → |
> | R02 | Tag(**tagName**) |
> | R03 | Question(**questionID**, title NN, fulltext NN, numVotes NN CK numVotes >= 0, <span dir="">numViews NN CK numViews >= 0, numAnswers NN CK numAnswers >= 0, date NN CK date <= Today, wasEdited NN DF 0, author </span>→<span dir=""> User</span> NN) |
> | R04 | <span dir="">Badge(**badgeName**, numSupports NN CK numSupports >= 0, date NN CK date <= Today)</span> |
> | R05 | <span dir="">User(**username**, name NN, email </span>UK <span dir="">NN, password NN, score NN, isRegistered NN, isModerator NN, isAdmin NN)</span> |
> | R06 | <span dir="">Answer(**answerID**, fulltext NN, numVotes NN CK numVotes >= 0, isCorrect NN, date NN CK date <= Today, questionID </span>→<span dir=""> Question </span>NN<span dir="">, username </span>→<span dir=""> User </span>NN<span dir="">)</span> |
> | R07 | <span dir="">Notification(**notificationID**, notificationText NN, date NN CK date <= Today, viewed NN DF 0, username </span>→<span dir=""> User </span>NN<span dir="">)</span> |
> | R08 | <span dir="">Comment(**commentID**, name NN, fulltext NN, numVotes NN CK numVotes >= 0, date NN CK date <= Today, answerID </span>→<span dir=""> Answer NN, username </span>→<span dir=""> User NN)</span> |
> | R09 | <span dir="">Report(**reportID**, reason NN, </span>date NN CK date <= Today<span dir="">, questionID </span>→<span dir=""> Question NN, answerID </span>→<span dir=""> Answer NN, commentID </span>→<span dir=""> Comment NN)</span> |
> | R10 | <span dir="">TopicTag(**topicID** </span>→<span dir=""> Topic, **tagID** </span>→<span dir=""> Tag)</span> |
> | R11 | <span dir="">UserTag(**username** </span>→<span dir=""> User, **tagName** </span>→<span dir=""> Tag)</span> |
> | R12 | <span dir="">UserBadgeAchievement(**username** </span>→<span dir=""> User, **badgeName** </span>→<span dir=""> Badge)</span> |
> | R13 | <span dir="">UserBadgeSupport(**username** </span>→<span dir=""> User, **badgeName** </span>→<span dir=""> Badge)</span> |
> | R14 | <span dir="">QuestionTag(**questionID** </span>→<span dir=""> Question, **tagName** </span>→<span dir=""> Tag)</span> |
> | R15 | <span dir="">QuestionUserFollower(**questionID** </span>→<span dir=""> Question, **username** </span>→<span dir=""> User)</span> |
>
> Table 1. Relational Schema
>
> <span dir="">Legend:</span>
>
> * <span dir="">UK = UNIQUE KEY</span>
> * <span dir="">NN = NOT NULL</span>
> * <span dir="">DF = DEFAULT</span>
> * <span dir="">CK = CHECK.</span>

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation: | Domain Name | Domain Specification | |-------------|----------------------| | Today | DATE DEFAULT CURRENT_DATE | | Priority | ENUM ('High', 'Medium', 'Low') |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization. | **TABLE R01** | User | |---------------|------| | **Keys** | { id }, { email } | | **Functional Dependencies:** | | | FD0101 | id → {email, name} | | FD0102 | email → {id, name} | | ... | ... | | **NORMAL FORM** | BCNF |

> If necessary, description of the changes necessary to convert the schema to BCNF.\
> Justification of the BCNF.

---

## A6: Indexes, triggers, transactions and database population

> Brief presentation of the artefact goals.

### 1. Database Workload

> A study of the predicted system load (database load). Estimate of tuples at each relation. | **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** | |------------------------|-------------------|------------------------|----------------------| | R01 | Table1 | units | dozens | | R03 | Table3 | units | dozens |

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries. | **Index** | IDX01 | |-----------|-------| | **Relation** | Relation where the index is applied | | **Attribute** | Attribute where the index is applied | | **Type** | B-tree, Hash, GiST or GIN | | **Cardinality** | Attribute cardinality: low/medium/high | | **Clustering** | Clustering of the index | | **Justification** | Justification for the proposed index | | `SQL code` | |

#### 2.2. Full-text Search Indices

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details. | **Index** | IDX01 | |-----------|-------| | **Relation** | Relation where the index is applied | | **Attribute** | Attribute where the index is applied | | **Type** | B-tree, Hash, GiST or GIN | | **Clustering** | Clustering of the index | | **Justification** | Justification for the proposed index | | `SQL code` | |

### 3. Triggers

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values. | **Trigger** | TRIGGER01 | |-------------|-----------| | **Description** | Trigger description, including reference to the business rules involved | | `SQL code` | |

### 4. Transactions

> Transactions needed to assure the integrity of the data. | SQL Reference | Transaction Name | |---------------|------------------| | Justification | Justification for the transaction. | | Isolation level | Isolation level of the transaction. | | `Complete SQL Code` | |

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements. The creation script includes the code necessary to build (and rebuild) the database. The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

> The complete database creation must be included here and also as a script in the repository.

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.

---

## Revision history

No changes were made yet.

---

GROUP2221, 03/10/2022

* Igor Diniz, up202000162@edu.fe.up.pt
* Isabella Colombarolli, up201900162@edu.fe.up.pt
* José Luís Rodrigues, up202008462@edu.fe.up.pt (Editor)
* Pedro Nunes, up201905396@edu.fe.up.pt