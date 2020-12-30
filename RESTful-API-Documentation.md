This documentation is a kind of duplication of the already generated Swagger documentation, but at the same time, this documentation serves for slightly different purposes. The purpose of this documentation is to convey the basic principles of designing a RESTful Web API, to clarify the problems that I had, and the solution is as follows.

**Endpoints:**

- [Users](#users)
- [Contacts](#contacts)
- [Conversations](#conversations)
- [ConversationMessages](#conversationmessages)
- [GroupAdministrators](#groupadministrators)
- [GroupBlacklists](#groupblacklists)
- [GroupMessages](#groupmessages)
- [Groups](#groups)
- [UserBlacklists](#userblacklists)
- [UserGroups](#usergroups)

---

# Users

| Method       | Endpoint             | Critical | Ready |
|--------------|----------------------|----------|-------|
| ```GET```    | /users               | No       | No    |
| ```POST```   | /users/signup        | Yes      | Yes   |
| ```POST```   | /users/signin        | Yes      | Yes   |
| ```PUT```    | /users/*```{id}```*  | Yes      | Yes   |
| ```DELETE``` | /users/*```{id}```*  | Yes      | Yes   |
| ```GET```    | /users/*```{jwt}```* | Yes      | Yes   |
| ```GET```    | /users/filter        | No       | No    |

---

| Method       | Endpoint                                    | Critical | Ready |
|--------------|---------------------------------------------|----------|-------|
| ```GET```    | /users/*```{user}```*/contacts              | Yes      | Yes   |
| ```GET```    | /users/*```{user}```*/conversation-messages | Yes      | No    |
| ```GET```    | /users/*```{user}```*/conversations         | Yes      | No    |
| ```GET```    | /users/*```{user}```*/group-administrators  | Yes      | No    |
| ```GET```    | /users/*```{user}```*/group-blacklists      | Yes      | No    |
| ```GET```    | /users/*```{user}```*/group-messages        | Yes      | No    |
| ```GET```    | /users/*```{user}```*/blacklists            | Yes      | No    |
| ```GET```    | /users/*```{user}```*/groups                | Yes      | No    |

# Contacts

> Mapping:
> - User

| Method       | Endpoint               | Critical | Ready |
|--------------|------------------------|----------|-------|
| ```GET```    | /contacts              | Yes      | Yes   |
| ```POST```   | /contacts              | Yes      | Yes   |
| ```PUT```    | /contacts/*```{id}```* | Yes      | Yes   |
| ```DELETE``` | /contacts/*```{id}```* | Yes      | Yes   |
| ```GET```    | /contacts/*```{id}```* | Yes      | Yes   |
| ```GET```    | /contacts/filter       | Yes      | Yes   |

# Conversations

> Mapping:
> - User

| Method       | Endpoint                    | Critical | Ready |
|--------------|-----------------------------|----------|-------|
| ```GET```    | /conversations              | Yes      | Yes   |
| ```POST```   | /conversations              | Yes      | Yes   |
| ```PUT```    | /conversations/*```{id}```* | Yes      | Yes   |
| ```DELETE``` | /conversations/*```{id}```* | Yes      | Yes   |
| ```GET```    | /conversations/*```{id}```* | Yes      | Yes   |
| ```GET```    | /conversations/filter       | No       | No    |

---

| Method    | Endpoint                                       | Critical | Ready |
|-----------|------------------------------------------------|----------|-------|
| ```GET``` | /conversations/*```{conversation}```*/messages | Yes      | Yes   |


# ConversationMessages

> Mapping:
> - Conversation
> - User

| Method       | Endpoint                            | Critical | Ready |
|--------------|-------------------------------------|----------|-------|
| ```GET```    | /conversation-messages              | Yes      | Yes   |
| ```POST```   | /conversation-messages              | Yes      | Yes   |
| ```PUT```    | /conversation-messages/*```{id}```* | Yes      | Yes   |
| ```DELETE``` | /conversation-messages/*```{id}```* | Yes      | Yes   |
| ```GET```    | /conversation-messages/*```{id}```* | Yes      | Yes   |
| ```GET```    | /conversation-messages/filter       | No       | No    |

# GroupAdministrators

> Mapping:
> - Group
> - User

| Method       | Endpoint                           | Critical | Ready |
|--------------|------------------------------------|----------|-------|
| ```GET```    | /group-administrators              | Yes      | No    |
| ```POST```   | /group-administrators              | Yes      | No    |
| ```PUT```    | /group-administrators/*```{id}```* | Yes      | No    |
| ```DELETE``` | /group-administrators/*```{id}```* | Yes      | No    |
| ```GET```    | /group-administrators/*```{id}```* | Yes      | No    |
| ```GET```    | /group-administrators/filter       | No       | No    |

# GroupBlacklists

> Mapping:
> - Group
> - User

| Method       | Endpoint                       | Critical | Ready |
|--------------|--------------------------------|----------|-------|
| ```GET```    | /group-blacklists              | Yes      | No    |
| ```POST```   | /group-blacklists              | Yes      | No    |
| ```PUT```    | /group-blacklists/*```{id}```* | Yes      | No    |
| ```DELETE``` | /group-blacklists/*```{id}```* | Yes      | No    |
| ```GET```    | /group-blacklists/*```{id}```* | Yes      | No    |
| ```GET```    | /group-blacklists/filter       | No       | No    |

# GroupMessages

> Mapping:
> - Group
> - User

| Method       | Endpoint                     | Critical | Ready |
|--------------|------------------------------|----------|-------|
| ```GET```    | /group-messages              | Yes      | No    |
| ```POST```   | /group-messages              | Yes      | No    |
| ```PUT```    | /group-messages/*```{id}```* | Yes      | No    |
| ```DELETE``` | /group-messages/*```{id}```* | Yes      | No    |
| ```GET```    | /group-messages/*```{id}```* | Yes      | No    |
| ```GET```    | /group-messages/filter       | No       | No    |

# Groups

| Method       | Endpoint             | Critical | Ready |
|--------------|----------------------|----------|-------|
| ```GET```    | /groups              | Yes      | Yes   |
| ```POST```   | /groups              | Yes      | Yes   |
| ```PUT```    | /groups/*```{id}```* | Yes      | Yes   |
| ```DELETE``` | /groups/*```{id}```* | Yes      | Yes   |
| ```GET```    | /groups/*```{id}```* | Yes      | Yes   |
| ```GET```    | /groups/filter       | No       | No    |

---

| Method    | Endpoint                               | Critical | Ready |
|-----------|----------------------------------------|----------|-------|
| ```GET``` | /groups/*```{group}```*/administrators | Yes      | No    |
| ```GET``` | /groups/*```{group}```*/blacklists     | Yes      | No    |
| ```GET``` | /groups/*```{group}```*/messages       | Yes      | No    |
| ```GET``` | /groups/*```{group}```*/users          | Yes      | No    |

# UserBlacklists

> Mapping:
> - User

| Method       | Endpoint                      | Critical | Ready |
|--------------|-------------------------------|----------|-------|
| ```GET```    | /user-blacklists              | Yes      | Yes   |
| ```POST```   | /user-blacklists              | Yes      | Yes   |
| ```PUT```    | /user-blacklists/*```{id}```* | Yes      | Yes   |
| ```DELETE``` | /user-blacklists/*```{id}```* | Yes      | Yes   |
| ```GET```    | /user-blacklists/*```{id}```* | Yes      | Yes   |
| ```GET```    | /user-blacklists/filter       | No       | No    |

# (?? - many to many) UserGroups

> Mapping:
> - Group
> - User

| Method       | Endpoint                  | Critical | Ready |
|--------------|---------------------------|----------|-------|
| ```GET```    | /user-groups              | Yes      | No    |
| ```POST```   | /user-groups              | Yes      | No    |
| ```PUT```    | /user-groups/*```{id}```* | Yes      | No    |
| ```DELETE``` | /user-groups/*```{id}```* | Yes      | No    |
| ```GET```    | /user-groups/*```{id}```* | Yes      | No    |
| ```GET```    | /user-groups/filter       | No       | No    |
