# EBD: Database Specification Component

> The project's goal is to provide a free and easy-to-use space online where people can not only ask questions but answer and interact with other people.

## A4: Conceptual Data Model

> The main goals of this artifact are to develop the UML class diagram, and, during this phase, be able to identify additional business rules.

### 1. Class Diagram

> The following image, illustrates the UML class diagram for the Ask FEUP project, and it is able to represent all requirements presented in A2.

<div>

![AskFEUP-UML](uploads/ff72133aed7000ee4d9f5b3c5aefa00f/AskFEUP-UML.jpeg)

</div>
<div>Figure 1. UML Class Diagram</div>

### 2. Additional Business Rules

> The following business rules are not present in the UML class diagram.

* BR03. User badges are dependent on the likes received on the user's questions and answers, and also on actions made by them (the first question, first answer, etc).
* BR07. The number of views, votes, answers, and supports of a badge should be calculated.

---

## A5: Relational Schema, validation and schema refinement

> The main goals of this artifact are to deploy the Relational Model from the UML, to identify the domains and also functional dependencies in relations, so that the schema may be validated.

### 1. Relational Schema

> The following table represents the conversion from an UML Class Diagram to a Relation Model of the Ask FEUP project.

> Relation schemas are specified in the compact notation:
> | Relation reference | Relation Compact Notation |
> |--------------------|---------------------------|
> | R01 | topic(**topic_id,** topic_name UK NN, num_views NN CK num_views >= 0) |
> | R02 | tag(**tag_id**, tag_name UK NN) |
> | R03 | question(**question_id**, title NN, full_text NN, num_votes NN CK num_votes >= 0, <span dir="">num_views NN CK num_views >= 0, num_answers NN CK num_answers >= 0, date NN CK date <= Today, was_edited NN DF 0, author </span>→<span dir=""> user</span> NN) |
> | R04 | <span dir="">badge(**badge_id**, badge_name UK NN)</span> |
> | R05 | <span dir="">user(**user_id**, username UK NN, email </span>UK <span dir="">NN, name NN, password NN, score NN, is_moderator NN, is_admin NN)</span> |
> | R06 | <span dir="">answer(**answer_id**, full_text NN, num_votes NN CK num_votes >= 0, is_correct NN, was_edited NN DF 0, date NN CK date <= Today, question_id </span>→<span dir=""> question </span>NN<span dir="">, user_id </span>→<span dir=""> user </span>NN<span dir="">)</span> |
> | R07 | <span dir="">notification(**notification_id**, notification_text NN, date NN CK date <= Today, viewed NN DF 0, </span>user_id<span dir=""> </span>→<span dir=""> user </span>NN<span dir="">)</span> |
> | R08 | <span dir="">comment(**comment_id**, full_text NN, num_votes NN CK num_votes >= 0, date NN CK date <= Today, </span>question_id→<span dir=""> question NN, answer_id </span>→<span dir=""> answer, </span>user_id<span dir=""> </span>→<span dir=""> user NN)</span> |
> | R09 | <span dir="">report(**report_id**, reason NN, </span>date NN CK date <= Today<span dir="">, question_id </span>→<span dir=""> question NN, answer_id </span>→<span dir=""> answer, comment_id </span>→<span dir=""> comment)</span> |
> | R10 | <span dir="">topic_tag(**topic_id** </span>→<span dir=""> topic, **tag_id** </span>→<span dir=""> tag)</span> |
> | R11 | <span dir="">user_tag(**user_id** </span>→<span dir=""> user, **tag_id** </span>→<span dir=""> tag)</span> |
> | R12 | <span dir="">user_badge_support (</span>**user_who_supports** → user, (**<span dir="">user_who_achieves</span>**<span dir="">, **badge_id)** </span>→<span dir=""> user_badge)</span> |
> | R13 | <span dir="">question_tag(**question_id** </span>→<span dir=""> question, **tag_id** </span>→<span dir=""> tag)</span> |
> | R14 | <span dir="">question_user_follower(**question_id** </span>→<span dir=""> question, </span>**user_id**<span dir=""> </span>→<span dir=""> user)</span> |
> | R15 | user_badge(**user_id** → user, **badge_id** → badge, num_supports NN CK num_supports >= 0, date NN CK date <= Today) |
>
> Table 1. Relational Schema
>
> <span dir="">Legend:</span>
>
> * <span dir="">UK = UNIQUE KEY</span>
> * <span dir="">NN = NOT NULL</span>
> * <span dir="">DF = DEFAULT</span>
> * <span dir="">CK = CHECK.</span>
>
> The generalization chosen for the user types (moderator, administrator, registered) was the "Use nulls" generalization, because the relations are overlapped with a small number of subclasses.

### 2. Domains
| Domain Name | Domain Specification |
|-------------|----------------------|
| Today | DATE CURRENT_DATE |

### 3. Schema validation
| **TABLE R01** | topic |
|---------------|-------|
| **Keys** | {topic_id}, {topic_name} |
| **Functional Dependencies:** |  |
| FD0101 | topic_id → {topic_name, num_views} |
| FD0102 | topic_name → {topic_id, num_views} |
| **NORMAL FORM** | BCNF |

| **TABLE R02** | tag |
|---------------|-----|
| **Keys** | {tag_id}, {tag_name} |
| **Functional Dependencies:** | None |
| FD0201 | tag_id → {tag_name} |
| FD0202 | tag_name → {tag_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R03** | question |
|---------------|----------|
| **Keys** | {question_id} |
| **Functional Dependencies:** |  |
| FD0301 | question_id → {title, full_text, num_votes, num_views, num_answers, date, was_edited, author} |
| **NORMAL FORM** | BCNF |

| **TABLE R04** | badge |
|---------------|-------|
| **Keys** | {badge_id}, {badge_name} |
| **Functional Dependencies:** |  |
| FD0401 | badge_id → {badge_name} |
| FD0402 | badge_name → {badge_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R05** | user |
|---------------|------|
| **Keys** | {user_id}, {username}, {email} |
| **Functional Dependencies:** |  |
| FD0501 | user_id → {username, email, name, password, score, is_moderator, is_admin} |
| FD0502 | username → {user_id, email, name, password, score, is_moderator, is_admin} |
| FD0503 | email → {user_id, username, name, password, score, is_moderator, is_admin} |
| **NORMAL FORM** | BCNF |

| **TABLE R06** | answer |
|---------------|--------|
| **Keys** | {answer_id} |
| **Functional Dependencies:** |  |
| FD0601 | answer_id → {full_text, num_votes, is_correct, date, question_id, user_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R07** | notification |
|---------------|--------------|
| **Keys** | {notification_id} |
| **Functional Dependencies:** |  |
| FD0701 | notification_id → {notification_text, date, viewed, user_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R08** | comment |
|---------------|---------|
| **Keys** | {comment_id} |
| **Functional Dependencies:** |  |
| FD0801 | comment_id → {full_text, num_votes, date, answer_id, user_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R09** | report |
|---------------|--------|
| **Keys** | {report_id} |
| **Functional Dependencies:** |  |
| FD0901 | report_id → {reason, date, question_id, answer_id, comment_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R10** | topic_tag |
|---------------|-----------|
| **Keys** | {topic_id, tag_id} |
| **Functional Dependencies:** | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R11** | user_tag |
|---------------|----------|
| **Keys** | {user_id, tag_id} |
| **Functional Dependencies:** | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R12** | user_badge_support |
|---------------|--------------------|
| **Keys** | {user_who_supports, user_who_achieves, badge_id} |
| **Functional Dependencies:** | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R13** | question_tag |
|---------------|--------------|
| **Keys** | {question_id, tag_id} |
| **Functional Dependencies:** | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R14** | question_user_follower |
|---------------|------------------------|
| **Keys** | {question_id, user_id} |
| **Functional Dependencies:** | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R15** | user_badge |
|---------------|------------|
| **Keys** | {user_id, badge_id} |
| **Functional Dependencies:** |  |
| FD1501 | user_id, badge_id → {num_supports, date} |
| **NORMAL FORM** | BCNF |

For every functional dependency X →<span dir=""> Y mentioned, X is a superkey of the respective relation schema. This is a sufficient condition for the relation to be in BCNF. Thus, we can conclude the relational schema is also in the BCNF</span>, and we do not need to normalize it.

---

## A6: Indexes, triggers, transactions and database population

> The main goal of this artifact is to develop the indexes, triggers, and transactions of the database, in addition to present the workload, the database schema, and the database population.

### 1. Database Workload
| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | topic | dozens | units per month |
| R02 | tag | hundreds | dozens per month |
| R03 | question | tens of thousands | dozens per day |
| R04 | badge | dozens | units per month |
| R05 | user | tens of thousands | dozens per week |
| R06 | answer | hundreds of thousands | hundreds per day |
| R07 | notification | hundreds of thousands | hundreds per day |
| R08 | comment | hundreds of thousands | hundreds per day |
| R09 | report | thousands | unit per day |
| R10 | topic_tag | hundreds | dozens per month |
| R11 | user_tag | thousands | dozens per week |
| R12 | user_badge_support | tens of thousands | hundreds per day |
| R13 | question_tag | tens of thousands | dozens per day |
| R14 | question_user_follower | thousands | dozens per week |
| R15 | user_badge | tens of thousands | hundreds per day |

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | Question |
| **Attribute** | num_votes |
| **Type** | B-tree |
| **Cardinality** | Medium |
| **Clustering** | No |
| **Justification** | We want to see the most relevant questions - the ones with the higher number of votes - thus meaning that we will be sorting questions following said criteria very often. A B-tree was chosen since we don't need exact matches, rather we need efficient sorting, which B-tree provides. Clustering was dismissed since this table has one of the biggest estimated growth values, thus making clustering inefficient |
| `SQL code` | `CREATE INDEX numVotesQuestion_idx ON "question" USING btree(num_votes);` |

| **Index** | IDX02 |
|-----------|-------|
| **Relation** | Comment |
| **Attribute** | num_votes |
| **Type** | B-tree |
| **Cardinality** | Medium |
| **Clustering** | No |
| **Justification** | We want to see the most relevant questions - the ones with the higher number of votes - thus meaning that we will be sorting comments following said criteria very often. A B-tree was chosen since we don't need exact matches, rather we need efficient sorting, which B-tree provides. Clustering was dismissed since the number of votes will have a significative number of updates, thus making it a setback. |
| `SQL code` | `CREATE INDEX numVotesComment_idx ON "comment" USING btree(num_votes);` |

#### 2.2. Full-text Search Indices

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | Question |
| **Attribute** | title, fulltext|
| **Type** | GiST |
| **Clustering** | No|
| **Justification** | Questions are the key aspect of our Q&A, thus we need to provide a fast lookup of questions, based on their title, or on the full question text itself. GIST type was selected because we expect a high volume of insertions in this table.|
| `SQL code` |
```sql 
ALTER TABLE question
ADD COLUMN tsvectors TSVECTOR;


CREATE FUNCTION question_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.title), 'A') ||
         setweight(to_tsvector('english', NEW.fulltext), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.title <> OLD.title OR NEW.fulltext <> OLD.fulltext) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.title), 'A') ||
             setweight(to_tsvector('english', NEW.fulltext), 'B')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER question_update
 BEFORE INSERT OR UPDATE ON question
 FOR EACH ROW
 EXECUTE PROCEDURE question_search_update();


CREATE INDEX search_idx ON question USING gist(tsvectors); 
``` 

### 3. Triggers

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER01</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Updates the corresponding num_answers attribute into table 'question' after adding new answer on the table 'answer'.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION num_answers_update() RETURNS TRIGGER AS
$FUNC1$
BEGIN
        IF (TG_OP = 'INSERT') THEN
                UPDATE question SET num_answers = num_answers + 1
                WHERE question_id = NEW.question_id; 
        
        ELSIF (TG_OP = 'DELETE') THEN
              UPDATE question SET num_answers = num_answers - 1
              WHERE question_id = OLD.question_id; 
        END IF;
        RETURN NULL;
END
$FUNC1$
LANGUAGE plpgsql;
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER02</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Updates the corresponding num_supports attribute into relation 'user_badge_support' after adding new support on the table 'user_badge'.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION num_supports_update() RETURNS TRIGGER AS 
$FUNC2$
BEGIN
    IF (TG_OP = 'INSERT') THEN
            UPDATE user_badge
            SET num_supports = num_supports + 1
            WHERE user_id = NEW.user_who_achieves AND badge_id = NEW.badge_id;
        
    ELSIF (TG_OP = 'DELETE') THEN
            UPDATE user_badge
            SET num_supports = num_supports - 1
            WHERE user_id = OLD.user_who_achieves AND badge_id = OLD.badge_id;
    END IF;
    RETURN NULL;
END
$FUNC2$
LANGUAGE plpgsql;

-- Create trigger to increment num of supports after insert on user_badge.
DROP TRIGGER IF EXISTS num_supports_update ON user_badge_support CASCADE;
CREATE TRIGGER num_supports_update
    AFTER INSERT OR DELETE ON user_badge_support 
    FOR EACH ROW EXECUTE FUNCTION num_supports_update();
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER03</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Add the badge 'First question' on the relation 'user_badge' after the user has posted his first question.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION first_question() RETURNS TRIGGER AS
$FUNC3$
BEGIN
        IF NOT EXISTS (SELECT * FROM question WHERE author_id = NEW.author_id) THEN
                INSERT INTO user_badge 
                    SELECT
                        NEW.author_id,
                        (SELECT badge_id FROM badge WHERE badge_name = 'First question'),
                        0,
                        now();
                UPDATE users SET score = score + 10 WHERE user_id = NEW.author_id; 
        END IF;
        RETURN NEW;

END
$FUNC3$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS first_question ON question CASCADE;
CREATE TRIGGER first_question
    BEFORE INSERT ON question
    FOR EACH ROW EXECUTE FUNCTION first_question();
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER04</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Add the badge 'First answer' on the relation 'user_badge' after the user has posted his first answer.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION first_answer() RETURNS TRIGGER AS
$FUNC4$
BEGIN
        IF NOT EXISTS (SELECT * FROM answer WHERE user_id = NEW.user_id) THEN
                INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
                	VALUES (
                                NEW.user_id,
                                (SELECT badge_id FROM badge WHERE badge_name = 'First answer'),
                                0,
                                now()
                            );
                UPDATE users SET score = score + 10 WHERE user_id = NEW.user_id; 
        END IF;
        RETURN NEW;

END
$FUNC4$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS first_answer ON answer CASCADE;
CREATE TRIGGER first_answer
    BEFORE INSERT ON answer
    FOR EACH ROW EXECUTE FUNCTION first_answer();
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER05</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>This trigger adds a new tuple on the relation 'user_badge' after a new user registers in the platform. This user accomplishes the badge 'Novice'.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION novice_achievement() RETURNS TRIGGER AS $FUNC5$
BEGIN
    
    INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
    VALUES (
                NEW.user_id,
                (SELECT badge_id FROM badge WHERE badge_name = 'Novice'),
                0,
                now()
            );
    RETURN NULL;
END
$FUNC5$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS novice_achievement ON users;
CREATE TRIGGER novice_achievement
    AFTER INSERT ON users
    FOR EACH ROW EXECUTE FUNCTION novice_achievement();
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER06</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>This trigger gives users badges after they surpass a score threshold.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION score_achievement() RETURNS TRIGGER AS $FUNC6$
BEGIN
    IF OLD.score < 100 AND NEW.score >= 100 THEN
        INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
        VALUES (
                    NEW.user_id,
                    (SELECT badge_id FROM badge WHERE badge_name = 'Rising star'),
                    0,
                    now()
                ); END IF;
    ELSIF OLD.score < 1000 AND NEW.score >= 1000 THEN
        INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
        VALUES (
                    NEW.user_id,
                    (SELECT badge_id FROM badge WHERE badge_name = 'Expert'),
                    0,
                    now()
                ); END IF;
    ELSIF OLD.score < 10000 AND NEW.score >= 10000 THEN
        INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
        VALUES (
                    NEW.user_id,
                    (SELECT badge_id FROM badge WHERE badge_name = 'Master'),
                    0,
                    now()
                ); END IF;
    END IF;
    RETURN NULL;
END
$FUNC6$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS score_achievement ON users;
CREATE TRIGGER score_achievement
    AFTER UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION score_achievement();
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER07</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>This trigger increments the user's score after a question has been posted by him.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION increment_score() RETURNS TRIGGER AS 
$FUNC7$
BEGIN
    IF (TG_TABLE_NAME = 'question') THEN
        UPDATE users SET score = score + 20 where user_id = NEW.author_id;
    ELSIF (TG_TABLE_NAME = 'answer' AND TG_OP = 'INSERT') THEN
        UPDATE users SET score = score + 50 where user_id = NEW.user_id;
    ELSIF (TG_TABLE_NAME = 'answer' AND TG_OP = 'UPDATE') THEN
        IF OLD.is_correct = 'No' AND NEW.is_correct = 'Yes' THEN
            UPDATE users SET score = score + 100 WHERE user_id = NEW.user_id;
        END IF; 
    ELSIF (TG_TABLE_NAME = 'comment') THEN
        UPDATE users SET score = score + 15 WHERE user_id = NEW.user_id;
    END IF;
    RETURN NULL;
END
$FUNC7$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS increment_score ON question CASCADE;
CREATE TRIGGER increment_score
    AFTER INSERT ON question
    FOR EACH ROW EXECUTE FUNCTION increment_score();
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER08</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>This trigger increments the user's score after an answer has been posted by him.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION increment_score() RETURNS TRIGGER AS 
$FUNC7$
BEGIN
    IF (TG_TABLE_NAME = 'question') THEN
        UPDATE users SET score = score + 20 where user_id = NEW.author_id;
    ELSIF (TG_TABLE_NAME = 'answer' AND TG_OP = 'INSERT') THEN
        UPDATE users SET score = score + 50 where user_id = NEW.user_id;
    ELSIF (TG_TABLE_NAME = 'answer' AND TG_OP = 'UPDATE') THEN
        IF OLD.is_correct = 'No' AND NEW.is_correct = 'Yes' THEN
            UPDATE users SET score = score + 100 WHERE user_id = NEW.user_id;
        END IF; 
    ELSIF (TG_TABLE_NAME = 'comment') THEN
        UPDATE users SET score = score + 15 WHERE user_id = NEW.user_id;
    END IF;
    RETURN NULL;
END
$FUNC7$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS increment_score ON answer CASCADE;
CREATE TRIGGER increment_score
    AFTER INSERT OR UPDATE ON answer
    FOR EACH ROW EXECUTE FUNCTION increment_score();
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER09</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>This trigger increments the user's score after a comment has been posted by him.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION increment_score() RETURNS TRIGGER AS 
$FUNC7$
BEGIN
    IF (TG_TABLE_NAME = 'question') THEN
        UPDATE users SET score = score + 20 where user_id = NEW.author_id;
    ELSIF (TG_TABLE_NAME = 'answer' AND TG_OP = 'INSERT') THEN
        UPDATE users SET score = score + 50 where user_id = NEW.user_id;
    ELSIF (TG_TABLE_NAME = 'answer' AND TG_OP = 'UPDATE') THEN
        UPDATE users SET score = score + 100 where user_id = NEW.user_id;
    ELSIF (TG_TABLE_NAME = 'comment') THEN
        UPDATE users SET score = score + 15 where user_id = NEW.user_id;
    END IF;
END
$FUNC7$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS increment_score ON comment;
CREATE TRIGGER increment_score
    AFTER INSERT ON comment
    FOR EACH ROW EXECUTE FUNCTION increment_score();
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER10</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Sets 'was_edited' attribute equals TRUE on the answer relation.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION was_edited() RETURNS TRIGGER AS
$FUNC8$
BEGIN
    IF TG_TABLE_NAME = 'answer' THEN
        IF OLD.full_text <> NEW.full_text THEN
            UPDATE TG_TABLE_NAME SET was_edited = 'Yes' WHERE user_id = NEW.user_id;
        END IF;
    ELSIF TG_TABLE_NAME = 'question' THEN
        IF OLD.full_text <> NEW.full_text THEN
            UPDATE TG_TABLE_NAME SET was_edited = 'Yes' WHERE user_id = NEW.author_id;
        END IF;     
    END IF;
    RETURN NULL;
END
$FUNC8$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS was_edited ON answer CASCADE;
CREATE TRIGGER was_edited
    AFTER UPDATE ON answer
    FOR EACH ROW EXECUTE FUNCTION was_edited();
```
</td>
</tr>
</table>

<table>
<tr>
<th>Trigger</th>
<th>TRIGGER11</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Sets 'was_edited' attribute equals TRUE on the question relation.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION was_edited() RETURNS TRIGGER AS
$FUNC8$
BEGIN
    IF TG_TABLE_NAME = 'answer' THEN
        IF OLD.full_text <> NEW.full_text THEN
            UPDATE TG_TABLE_NAME SET was_edited = 'Yes' WHERE user_id = NEW.user_id;
        END IF;
    ELSIF TG_TABLE_NAME = 'question' THEN
        IF OLD.full_text <> NEW.full_text THEN
            UPDATE TG_TABLE_NAME SET was_edited = 'Yes' WHERE user_id = NEW.author_id;
        END IF;     
    END IF;
    RETURN NULL;
END
$FUNC8$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS was_edited ON question CASCADE;
CREATE TRIGGER was_edited
    AFTER UPDATE ON quetion
    FOR EACH ROW EXECUTE FUNCTION was_edited();
```
</td>
</tr>
</table>

### 4. Transactions

> Transactions needed to assure the integrity of the data. 

| SQL Reference | Post Question | 
|---------------|---------------| 
| Justification | To ensure data integrity, all the code must execute without errors to respect the atomicity property present in the post question. In that way, if any error occurs during the insertions, a ROLLBACK is issued. The Repeatable Read isolation is necessary to avoid a phantom read (in case of someone access a question that had a problem with the tag insertion and will be deleted after). This isolation level also guarantees an update on question_id for a concurrent transaction will not happen, which would result in inconsistent data. | 
| Isolation level | Repeatable Read |

```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
INSERT INTO question
    (question_id,title,full_text,num_votes,num_views,num_answers,date,was_edited,author_id)
    VALUES
    ($question_id, $title ,$full_text, $num_votes, $num_views, $num_answers, $date, $was_edited, $author_id);

-- It's possible to insert as many tags as necessary 
INSERT INTO question_tag (question_id, tag_id)
    VALUES
        (currval(pg_get_serial_sequence('question', 'question_id')), $tag_id1);
    INSERT INTO question_tag 
        (question_id, tag_id)
    VALUES
        (currval(pg_get_serial_sequence('question', 'question_id')), $tag_id2);
COMMIT;
```
| SQL Reference | Edit Question |
|---------------|---------------|
| Justification | To ensure data integrity, all the code must execute without errors to respect the atomicity property present in the question. The Repeatable Read Isolation is necessary for the edit question to avoid lost updates made by the administrator or moderator in a current edition. |
| Isolation level | Repeatable Read |

```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- Update title and content, both mandatory. So can't be deleted. 
UPDATE question
    SET full_text = $full_text, was_edited = TRUE
        WHERE question_id = $question_id;

-- Add a tag (as much as necessary)
INSERT INTO question_tag (question_id, tag_id)
    VALUES ($question_id, $tag_id1);

INSERT INTO question_tag (question_id, tag_id)
    VALUES ($question_id, $tag_id2);

-- Remove a tag (as much as necessary)
DELETE FROM question_tag
    WHERE question_id = $question_id AND tag_id = $tag_id3;

DELETE FROM question_tag
    WHERE question_id = $question_id AND tag_id = $tag_id4;

DELETE FROM question_tag
    WHERE question_id = $question_id AND tag_id = $tag_id5;

COMMIT;
```
| SQL Reference | Manage Tags |
|---------------|-------------|
| Justification | To ensure data integrity, all the code must execute without errors to respect the atomicity property present between the topics and their tags. In that way, if any error occurs during the insertions, a ROLLBACK is issued. The Repeatable Read isolation is necessary to avoid a phantom read (in case of someone access a tag that had a problem with the topic insertion and will be deleted after). |
| Isolation level | Repeatable Read |

```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
INSERT INTO topic (topic_id, topic_name, num_views)
    VALUES($topic_id, $topic_name, $num_views);

-- Add a tag (as much as necessary)
INSERT INTO tag (tag_id, tag_name)
    VALUES ($tag_id1, $tag_name1);

INSERT INTO tag (tag_id, tag_name)
    VALUES ($tag_id2, $tag_name2);

INSERT INTO topic_tag (topic_id,tag_id)
    VALUES($topic_id, $tag_id1),
    ($topic_id, $tag_id2);

COMMIT;
```

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements. The creation script includes the code necessary to build (and rebuild) the database. The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

```sql
DROP SCHEMA IF EXISTS lbaw2221 CASCADE;
CREATE SCHEMA lbaw2221;
SET search_path TO lbaw2221;

DROP TABLE IF EXISTS topic CASCADE;
CREATE TABLE topic(
    topic_id INTEGER PRIMARY KEY,
    topic_name TEXT UNIQUE NOT NULL, 
    num_views INTEGER NOT NULL
);

DROP TABLE IF EXISTS tag CASCADE;
CREATE TABLE tag(
    tag_id SERIAL PRIMARY KEY,
    tag_name TEXT UNIQUE NOT NULL
);

DROP TABLE IF EXISTS badge CASCADE;
CREATE TABLE badge(
    badge_id SERIAL PRIMARY KEY, 
    badge_name TEXT UNIQUE NOT NULL
);

DROP TABLE IF EXISTS users CASCADE;
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username TEXT UNIQUE,
    email TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    password TEXT NOT NULL, 
    score INTEGER NOT NULL,
    is_moderator BOOLEAN NOT NULL,
    is_admin BOOLEAN NOT NULL
);

DROP TABLE IF EXISTS question CASCADE;
CREATE TABLE question (
    question_id SERIAL PRIMARY KEY, 
    title TEXT NOT NULL,
    full_text TEXT NOT NULL, 
    num_votes INTEGER NOT NULL CHECK (num_votes >= 0),
    num_views INTEGER NOT NULL CHECK (num_views >= 0),
    num_answers INTEGER NOT NULL CHECK (num_answers >= 0),
    date DATE NOT NULL CHECK (date <= CURRENT_TIMESTAMP),
    was_edited BOOLEAN NOT NULL DEFAULT FALSE,
    author_id INTEGER REFERENCES users (user_id) ON UPDATE CASCADE ON DELETE SET NULL
);


DROP TABLE IF EXISTS answer CASCADE;
CREATE TABLE answer (
    answer_id SERIAL PRIMARY KEY,
    full_text TEXT NOT NULL,
    num_votes INTEGER NOT NULL CHECK (num_votes >= 0),
    is_correct BOOLEAN NOT NULL,
    was_edited BOOLEAN NOT NULL DEFAULT FALSE,
    date TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL CHECK (date <= CURRENT_TIMESTAMP),
    question_id INTEGER NOT NULL REFERENCES question (question_id) ON UPDATE CASCADE ON DELETE CASCADE,
    user_id INTEGER NOT NULL REFERENCES users (user_id) ON UPDATE CASCADE ON DELETE SET NULL
);

DROP TABLE IF EXISTS notification CASCADE;
CREATE TABLE notification (
    notification_id SERIAL PRIMARY KEY,
    notification_text TEXT NOT NULL,
    date TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL CHECK (date <= CURRENT_TIMESTAMP),
    viewed BOOLEAN NOT NULL DEFAULT FALSE,
    user_id INTEGER NOT NULL REFERENCES users (user_id) ON UPDATE CASCADE ON DELETE SET NULL
);

DROP TABLE IF EXISTS comment CASCADE;
CREATE TABLE comment(
  comment_id SERIAL PRIMARY key,
  full_text TEXT NOT NULL,
  num_votes INTEGER NOT NULL CONSTRAINT num_votes_ck CHECK (num_votes >= 0),
  date DATE NOT NULL CHECK (date <= CURRENT_TIMESTAMP),
  question_id INTEGER NOT NULL REFERENCES question (question_id) ON UPDATE CASCADE ON DELETE CASCADE, 
  answer_id INTEGER REFERENCES answer (answer_id) ON UPDATE CASCADE ON DELETE CASCADE, 
  user_id INTEGER NOT NULL REFERENCES users (user_id) ON UPDATE CASCADE ON DELETE SET NULL
 );
 
 DROP TABLE IF EXISTS report CASCADE;
 create table report(
   report_id SERIAL PRIMARY KEY,
   reason TEXT NOT NULL,
   date DATE NOT NULL CHECK (date <= CURRENT_TIMESTAMP),
   question_id INTEGER NOT NULL REFERENCES question (question_id) ON UPDATE CASCADE ON DELETE CASCADE,
   answer_id INTEGER REFERENCES answer (answer_id) ON UPDATE CASCADE ON DELETE CASCADE,
   comment_id INTEGER REFERENCES comment (comment_id) ON UPDATE CASCADE ON DELETE CASCADE
);

DROP TABLE IF EXISTS topic_tag CASCADE;
CREATE TABLE topic_tag(
        topic_id INTEGER REFERENCES topic (topic_id) ON UPDATE CASCADE,
        tag_id INTEGER REFERENCES tag (tag_id) ON UPDATE CASCADE,
        PRIMARY KEY (topic_id, tag_id)
);


DROP TABLE IF EXISTS user_tag CASCADE;
CREATE table user_tag(
        user_id INTEGER REFERENCES users (user_id) ON UPDATE CASCADE,
        tag_id INTEGER REFERENCES tag (tag_id) ON UPDATE CASCADE,
        PRIMARY KEY (user_id, tag_id)
);

DROP TABLE IF EXISTS user_badge CASCADE;
CREATE TABLE user_badge
(
    user_id INTEGER,
    badge_id INTEGER,
    num_supports INTEGER,
    date TIMESTAMP
    WITH TIME ZONE DEFAULT now() NOT NULL CHECK (date <= CURRENT_TIMESTAMP),
    PRIMARY KEY (user_id, badge_id)
);

DROP TABLE IF EXISTS user_badge_support CASCADE;
CREATE TABLE user_badge_support
(
    user_who_supports INTEGER REFERENCES users (user_id) ON UPDATE CASCADE,
    user_who_achieves INTEGER,
    badge_id INTEGER,
    PRIMARY KEY (user_who_supports, user_who_achieves, badge_id),
    FOREIGN KEY (user_who_achieves, badge_id) REFERENCES user_badge (user_id, badge_id)
);

DROP TABLE IF EXISTS question_tag CASCADE;
CREATE TABLE question_tag
(
    question_id INTEGER,
    tag_id INTEGER,
    PRIMARY KEY (question_id, tag_id)
);

DROP TABLE IF EXISTS question_user_follower CASCADE;
CREATE TABLE question_user_follower
(
    question_id INTEGER REFERENCES question (question_id) ON UPDATE CASCADE,
    user_id INTEGER REFERENCES users (user_id) ON UPDATE CASCADE,
    PRIMARY KEY (question_id, user_id)
);



--Triggers

-- Create trigger to increment num of answers after insert on questions.
CREATE OR REPLACE FUNCTION num_answers_update() RETURNS TRIGGER AS
$FUNC1$
BEGIN
        IF (TG_OP = 'INSERT') THEN
                UPDATE question SET num_answers = num_answers + 1
                WHERE question_id = NEW.question_id; 
        
        ELSIF (TG_OP = 'DELETE') THEN
              UPDATE question SET num_answers = num_answers - 1
              WHERE question_id = OLD.question_id; 
        END IF;
        RETURN NULL;
END
$FUNC1$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS num_answers_update ON answer CASCADE;
CREATE TRIGGER num_answers_update
    AFTER INSERT OR DELETE ON answer
    FOR EACH ROW EXECUTE FUNCTION num_answers_update();


CREATE OR REPLACE FUNCTION num_supports_update() RETURNS TRIGGER AS 
$FUNC2$
BEGIN
    IF (TG_OP = 'INSERT') THEN
            UPDATE user_badge
            SET num_supports = num_supports + 1
            WHERE user_id = NEW.user_who_achieves AND badge_id = NEW.badge_id;
        
    ELSIF (TG_OP = 'DELETE') THEN
            UPDATE user_badge
            SET num_supports = num_supports - 1
            WHERE user_id = OLD.user_who_achieves AND badge_id = OLD.badge_id;
    END IF;
    RETURN NULL;
END
$FUNC2$
LANGUAGE plpgsql;

-- Create trigger to increment num of supports after insert on user_badge.
DROP TRIGGER IF EXISTS num_supports_update ON user_badge_support CASCADE;
CREATE TRIGGER num_supports_update
    AFTER INSERT OR DELETE ON user_badge_support 
    FOR EACH ROW EXECUTE FUNCTION num_supports_update();


-- Create trigger to increment num of answers after insert on questions.
CREATE OR REPLACE FUNCTION first_question() RETURNS TRIGGER AS
$FUNC3$
BEGIN
        IF NOT EXISTS (SELECT * FROM question WHERE author_id = NEW.author_id) THEN
                INSERT INTO user_badge 
                    SELECT
                        NEW.author_id,
                        (SELECT badge_id FROM badge WHERE badge_name = 'First question'),
                        0,
                        now();
                UPDATE users SET score = score + 10 WHERE user_id = NEW.author_id; 
        END IF;
        RETURN NEW;

END
$FUNC3$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS first_question ON question CASCADE;
CREATE TRIGGER first_question
    BEFORE INSERT ON question
    FOR EACH ROW EXECUTE FUNCTION first_question();


--
CREATE OR REPLACE FUNCTION first_answer() RETURNS TRIGGER AS
$FUNC4$
BEGIN
        IF NOT EXISTS (SELECT * FROM answer WHERE user_id = NEW.user_id) THEN
                INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
                	VALUES (
                                NEW.user_id,
                                (SELECT badge_id FROM badge WHERE badge_name = 'First answer'),
                                0,
                                now()
                            );
                UPDATE users SET score = score + 10 WHERE user_id = NEW.user_id; 
        END IF;
        RETURN NEW;

END
$FUNC4$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS first_answer ON answer CASCADE;
CREATE TRIGGER first_answer
    BEFORE INSERT ON answer
    FOR EACH ROW EXECUTE FUNCTION first_answer();


--
CREATE OR REPLACE FUNCTION novice_achievement() RETURNS TRIGGER AS $FUNC5$
BEGIN
    
    INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
    VALUES (
                NEW.user_id,
                (SELECT badge_id FROM badge WHERE badge_name = 'Novice'),
                0,
                now()
            );
    RETURN NULL;
END
$FUNC5$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS novice_achievement ON users CASCADE;
CREATE TRIGGER novice_achievement
    AFTER INSERT ON users
    FOR EACH ROW EXECUTE FUNCTION novice_achievement();


--
CREATE OR REPLACE FUNCTION score_achievement() RETURNS TRIGGER AS $FUNC6$
BEGIN
    IF OLD.score < 100 AND NEW.score >= 100 THEN
        INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
        VALUES (
                    NEW.user_id,
                    (SELECT badge_id FROM badge WHERE badge_name = 'Rising star'),
                    0,
                    now()
                );
    ELSIF OLD.score < 1000 AND NEW.score >= 1000 THEN
        INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
        VALUES (
                    NEW.user_id,
                    (SELECT badge_id FROM badge WHERE badge_name = 'Expert'),
                    0,
                    now()
                );
    ELSIF OLD.score < 10000 AND NEW.score >= 10000 THEN
        INSERT INTO user_badge (user_id, badge_id, num_supports, date) 
        VALUES (
                    NEW.user_id,
                    (SELECT badge_id FROM badge WHERE badge_name = 'Master'),
                    0,
                    now()
                );
    END IF;
    RETURN NULL;
END
$FUNC6$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS score_achievement ON users CASCADE;
CREATE TRIGGER score_achievement
    AFTER UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION score_achievement();


CREATE OR REPLACE FUNCTION increment_score() RETURNS TRIGGER AS 
$FUNC7$
BEGIN
    IF (TG_TABLE_NAME = 'question') THEN
        UPDATE users SET score = score + 20 where user_id = NEW.author_id;
    ELSIF (TG_TABLE_NAME = 'answer' AND TG_OP = 'INSERT') THEN
        UPDATE users SET score = score + 50 where user_id = NEW.user_id;
    ELSIF (TG_TABLE_NAME = 'answer' AND TG_OP = 'UPDATE') THEN
        IF OLD.is_correct = 'No' AND NEW.is_correct = 'Yes' THEN
            UPDATE users SET score = score + 100 WHERE user_id = NEW.user_id;
        END IF; 
    ELSIF (TG_TABLE_NAME = 'comment') THEN
        UPDATE users SET score = score + 15 WHERE user_id = NEW.user_id;
    END IF;
    RETURN NULL;
END
$FUNC7$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS increment_score ON question CASCADE;
CREATE TRIGGER increment_score
    AFTER INSERT ON question
    FOR EACH ROW EXECUTE FUNCTION increment_score();

DROP TRIGGER IF EXISTS increment_score ON answer CASCADE;
CREATE TRIGGER increment_score
    AFTER INSERT OR UPDATE ON answer
    FOR EACH ROW EXECUTE FUNCTION increment_score();

DROP TRIGGER IF EXISTS increment_score ON comment CASCADE;
CREATE TRIGGER increment_score
    AFTER INSERT ON comment
    FOR EACH ROW EXECUTE FUNCTION increment_score();


CREATE OR REPLACE FUNCTION was_edited() RETURNS TRIGGER AS
$FUNC8$
BEGIN
    IF TG_TABLE_NAME = 'answer' THEN
        IF OLD.full_text <> NEW.full_text THEN
            UPDATE answer SET was_edited = 'Yes' WHERE user_id = NEW.user_id;
        END IF;
    ELSIF TG_TABLE_NAME = 'question' THEN
        IF OLD.full_text <> NEW.full_text THEN
            UPDATE question SET was_edited = 'Yes' WHERE author_id = NEW.author_id;
        END IF;     
    END IF;
    RETURN NULL;
END
$FUNC8$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS was_edited ON answer CASCADE;
CREATE TRIGGER was_edited
    AFTER UPDATE ON answer
    FOR EACH ROW EXECUTE FUNCTION was_edited();

DROP TRIGGER IF EXISTS was_edited ON question CASCADE;
CREATE TRIGGER was_edited
    AFTER UPDATE ON question
    FOR EACH ROW EXECUTE FUNCTION was_edited();


--INDEXES

DROP INDEX IF EXISTS numVotesComment_idx CASCADE;
CREATE INDEX numVotesComment_idx ON comment USING btree(num_votes);
DROP INDEX IF EXISTS numVotesQuestion_idx CASCADE;
CREATE INDEX numVotesQuestion_idx ON comment USING btree(num_votes);
	
ALTER TABLE question
ADD COLUMN tsvectors TSVECTOR;


CREATE OR REPLACE FUNCTION question_search_update() RETURNS TRIGGER AS $$
BEGIN
 IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
         setweight(to_tsvector('english', NEW.title), 'A') ||
         setweight(to_tsvector('english', NEW.full_text), 'B')
        );
 END IF;
 IF TG_OP = 'UPDATE' THEN
         IF (NEW.title <> OLD.title OR NEW.full_text <> OLD.full_text) THEN
           NEW.tsvectors = (
             setweight(to_tsvector('english', NEW.title), 'A') ||
             setweight(to_tsvector('english', NEW.full_text), 'B')
           );
         END IF;
 END IF;
 RETURN NEW;
END $$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS question_update ON question CASCADE;
CREATE TRIGGER question_update
 BEFORE INSERT OR UPDATE ON question
 FOR EACH ROW
 EXECUTE PROCEDURE question_search_update();

DROP INDEX IF EXISTS search_idx CASCADE;
CREATE INDEX search_idx ON question USING gist(tsvectors);
```

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.

```sql
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (1,'Programming',345);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (2,'Animals',172);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (3,'Birds',97);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (4,'Books',137);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (5,'Buildings',127);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (6,'Cars',125);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (7,'Celebrities',195);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (8,'Celebrations',71);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (9,'Cities',188);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (10,'Clothes',72);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (11,'Comic book',99);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (12,'Countries',127);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (13,'Currencies',145);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (14,'Diseases',83);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (15,'Drinks',179);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (16,'Electronic goods',63);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (17,'Movies',62);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (18,'Food',100);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (19,'Football',175);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (20,'Hobbies',138);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (21,'Jobs',116);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (22,'Languages',114);
INSERT INTO topic(topic_id,topic_name,num_views) VALUES (23,'Music',178);

INSERT INTO tag(tag_id,tag_name) VALUES (1,'javascript');
INSERT INTO tag(tag_id,tag_name) VALUES (2,'python');
INSERT INTO tag(tag_id,tag_name) VALUES (3,'java');
INSERT INTO tag(tag_id,tag_name) VALUES (4,'c#');
INSERT INTO tag(tag_id,tag_name) VALUES (5,'php');
INSERT INTO tag(tag_id,tag_name) VALUES (6,'android');
INSERT INTO tag(tag_id,tag_name) VALUES (7,'html');
INSERT INTO tag(tag_id,tag_name) VALUES (8,'jquery');
INSERT INTO tag(tag_id,tag_name) VALUES (9,'c++');
INSERT INTO tag(tag_id,tag_name) VALUES (10,'css');
INSERT INTO tag(tag_id,tag_name) VALUES (11,'ios');
INSERT INTO tag(tag_id,tag_name) VALUES (12,'mysql');
INSERT INTO tag(tag_id,tag_name) VALUES (13,'sql');
INSERT INTO tag(tag_id,tag_name) VALUES (14,'r');
INSERT INTO tag(tag_id,tag_name) VALUES (15,'node.js');
INSERT INTO tag(tag_id,tag_name) VALUES (16,'reactjs');
INSERT INTO tag(tag_id,tag_name) VALUES (17,'arrays');
INSERT INTO tag(tag_id,tag_name) VALUES (18,'c');
INSERT INTO tag(tag_id,tag_name) VALUES (19,'consectetur');
INSERT INTO tag(tag_id,tag_name) VALUES (20,'tempora');
INSERT INTO tag(tag_id,tag_name) VALUES (21,'quaerat');
INSERT INTO tag(tag_id,tag_name) VALUES (22,'neque');
INSERT INTO tag(tag_id,tag_name) VALUES (23,'labore');
INSERT INTO tag(tag_id,tag_name) VALUES (24,'quisquam');
INSERT INTO tag(tag_id,tag_name) VALUES (25,'lorem');
INSERT INTO tag(tag_id,tag_name) VALUES (26,'quisquamont');
INSERT INTO tag(tag_id,tag_name) VALUES (27,'modi');
INSERT INTO tag(tag_id,tag_name) VALUES (28,'aliquam');
INSERT INTO tag(tag_id,tag_name) VALUES (29,'velit');
INSERT INTO tag(tag_id,tag_name) VALUES (30,'magnam');
INSERT INTO tag(tag_id,tag_name) VALUES (31,'voluptatem');
INSERT INTO tag(tag_id,tag_name) VALUES (32,'quaeratus');
INSERT INTO tag(tag_id,tag_name) VALUES (33,'quaeratis');
INSERT INTO tag(tag_id,tag_name) VALUES (34,'dolore');
INSERT INTO tag(tag_id,tag_name) VALUES (35,'temporalius');
INSERT INTO tag(tag_id,tag_name) VALUES (36,'dolor');
INSERT INTO tag(tag_id,tag_name) VALUES (37,'etincidunt');
INSERT INTO tag(tag_id,tag_name) VALUES (38,'ipsum');
INSERT INTO tag(tag_id,tag_name) VALUES (39,'eius');
INSERT INTO tag(tag_id,tag_name) VALUES (40,'adipisci');
INSERT INTO tag(tag_id,tag_name) VALUES (41,'quisqumanos');
  
INSERT INTO badge (badge_id,badge_name)
VALUES
  (1, 'First question'),
  (2, 'First answer'),
  (3, 'Novice'),
  (4, 'Rising star'),
  (5, 'Expert'),
  (6, 'Master');
```

---

## Revision history

No changes were made yet.

---

GROUP2221, 03/10/2022

* Igor Diniz, up202000162@edu.fe.up.pt
* Isabella Colombarolli, up201900162@edu.fe.up.pt
* José Luís Rodrigues, up202008462@edu.fe.up.pt (Editor)
* Pedro Nunes, up201905396@edu.fe.up.pt