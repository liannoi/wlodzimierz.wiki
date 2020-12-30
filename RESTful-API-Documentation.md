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

| Method       | Endpoint             | Critical | Ready   |
|--------------|----------------------|----------|---------|
| ```GET```    | /users               | No       | Unknown |
| ```POST```   | /users/signup        | Yes      | Unknown |
| ```POST```   | /users/signin        | Yes      | Unknown |
| ```PUT```    | /users/*```{id}```*  | Yes      | Unknown |
| ```DELETE``` | /users/*```{id}```*  | Yes      | Unknown |
| ```GET```    | /users/*```{jwt}```* | Yes      | Unknown |
| ```GET```    | /users/filter        | No       | Unknown |

---

| Method       | Endpoint                                    | Critical | Ready   |
|--------------|---------------------------------------------|----------|---------|
| ```GET```    | /users/*```{user}```*/contacts              | Yes      | Unknown |
| ```GET```    | /users/*```{user}```*/conversation-messages | Yes      | Unknown |
| ```GET```    | /users/*```{user}```*/conversations         | Yes      | Unknown |
| ```GET```    | /users/*```{user}```*/group-administrators  | Yes      | Unknown |
| ```GET```    | /users/*```{user}```*/group-blacklists      | Yes      | Unknown |
| ```GET```    | /users/*```{user}```*/group-messages        | Yes      | Unknown |
| ```GET```    | /users/*```{user}```*/blacklists            | Yes      | Unknown |
| ```GET```    | /users/*```{user}```*/groups                | Yes      | Unknown |

# Contacts

> Mapping:
> - User

| Method       | Endpoint               | Critical | Ready   |
|--------------|------------------------|----------|---------|
| ```GET```    | /contacts              | Yes      | Unknown |
| ```POST```   | /contacts              | Yes      | Unknown |
| ```PUT```    | /contacts/*```{id}```* | Yes      | Unknown |
| ```DELETE``` | /contacts/*```{id}```* | Yes      | Unknown |
| ```GET```    | /contacts/*```{id}```* | Yes      | Unknown |
| ```GET```    | /contacts/filter       | No       | Unknown |

# Conversations

> Mapping:
> - User

| Method       | Endpoint                    | Critical | Ready   |
|--------------|-----------------------------|----------|---------|
| ```GET```    | /conversations              | Yes      | Unknown |
| ```POST```   | /conversations              | Yes      | Unknown |
| ```PUT```    | /conversations/*```{id}```* | Yes      | Unknown |
| ```DELETE``` | /conversations/*```{id}```* | Yes      | Unknown |
| ```GET```    | /conversations/*```{id}```* | Yes      | Unknown |
| ```GET```    | /conversations/filter       | No       | Unknown |

---

| Method    | Endpoint                                       | Critical | Ready   |
|-----------|------------------------------------------------|----------|---------|
| ```GET``` | /conversations/*```{conversation}```*/messages | Yes      | Unknown |


# ConversationMessages

> Mapping:
> - Conversation
> - User

| Method       | Endpoint                            | Critical | Ready   |
|--------------|-------------------------------------|----------|---------|
| ```GET```    | /conversation-messages              | Yes      | Unknown |
| ```POST```   | /conversation-messages              | Yes      | Unknown |
| ```PUT```    | /conversation-messages/*```{id}```* | Yes      | Unknown |
| ```DELETE``` | /conversation-messages/*```{id}```* | Yes      | Unknown |
| ```GET```    | /conversation-messages/*```{id}```* | Yes      | Unknown |
| ```GET```    | /conversation-messages/filter       | No       | Unknown |

# GroupAdministrators

> Mapping:
> - Group
> - User

| Method       | Endpoint                           | Critical | Ready   |
|--------------|------------------------------------|----------|---------|
| ```GET```    | /group-administrators              | Yes      | Unknown |
| ```POST```   | /group-administrators              | Yes      | Unknown |
| ```PUT```    | /group-administrators/*```{id}```* | Yes      | Unknown |
| ```DELETE``` | /group-administrators/*```{id}```* | Yes      | Unknown |
| ```GET```    | /group-administrators/*```{id}```* | Yes      | Unknown |
| ```GET```    | /group-administrators/filter       | No       | Unknown |

# GroupBlacklists

> Mapping:
> - Group
> - User

| Method       | Endpoint                       | Critical | Ready   |
|--------------|--------------------------------|----------|---------|
| ```GET```    | /group-blacklists              | Yes      | Unknown |
| ```POST```   | /group-blacklists              | Yes      | Unknown |
| ```PUT```    | /group-blacklists/*```{id}```* | Yes      | Unknown |
| ```DELETE``` | /group-blacklists/*```{id}```* | Yes      | Unknown |
| ```GET```    | /group-blacklists/*```{id}```* | Yes      | Unknown |
| ```GET```    | /group-blacklists/filter       | No       | Unknown |

# GroupMessages

> Mapping:
> - Group
> - User

| Method       | Endpoint                     | Critical | Ready   |
|--------------|------------------------------|----------|---------|
| ```GET```    | /group-messages              | Yes      | Unknown |
| ```POST```   | /group-messages              | Yes      | Unknown |
| ```PUT```    | /group-messages/*```{id}```* | Yes      | Unknown |
| ```DELETE``` | /group-messages/*```{id}```* | Yes      | Unknown |
| ```GET```    | /group-messages/*```{id}```* | Yes      | Unknown |
| ```GET```    | /group-messages/filter       | No       | Unknown |

# Groups

| Method       | Endpoint             | Critical | Ready   |
|--------------|----------------------|----------|---------|
| ```GET```    | /groups              | Yes      | Unknown |
| ```POST```   | /groups              | Yes      | Unknown |
| ```PUT```    | /groups/*```{id}```* | Yes      | Unknown |
| ```DELETE``` | /groups/*```{id}```* | Yes      | Unknown |
| ```GET```    | /groups/*```{id}```* | Yes      | Unknown |
| ```GET```    | /groups/filter       | No       | Unknown |

---

| Method    | Endpoint                               | Critical | Ready   |
|-----------|----------------------------------------|----------|---------|
| ```GET``` | /groups/*```{group}```*/administrators | Yes      | Unknown |
| ```GET``` | /groups/*```{group}```*/blacklists     | Yes      | Unknown |
| ```GET``` | /groups/*```{group}```*/messages       | Yes      | Unknown |
| ```GET``` | /groups/*```{group}```*/users          | Yes      | Unknown |

# UserBlacklists

> Mapping:
> - User

| Method       | Endpoint                      | Critical | Ready   |
|--------------|-------------------------------|----------|---------|
| ```GET```    | /user-blacklists              | Yes      | Unknown |
| ```POST```   | /user-blacklists              | Yes      | Unknown |
| ```PUT```    | /user-blacklists/*```{id}```* | Yes      | Unknown |
| ```DELETE``` | /user-blacklists/*```{id}```* | Yes      | Unknown |
| ```GET```    | /user-blacklists/*```{id}```* | Yes      | Unknown |
| ```GET```    | /user-blacklists/filter       | No       | Unknown |

# UserGroups

> Mapping:
> - Group
> - User

| Method       | Endpoint                  | Critical | Ready   |
|--------------|---------------------------|----------|---------|
| ```GET```    | /user-groups              | Yes      | Unknown |
| ```POST```   | /user-groups              | Yes      | Unknown |
| ```PUT```    | /user-groups/*```{id}```* | Yes      | Unknown |
| ```DELETE``` | /user-groups/*```{id}```* | Yes      | Unknown |
| ```GET```    | /user-groups/*```{id}```* | Yes      | Unknown |
| ```GET```    | /user-groups/filter       | No       | Unknown |
