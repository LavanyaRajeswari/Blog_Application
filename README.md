# Blog_Application

## Overview

Blog Application is a RESTful backend application built using:

* Spring Boot
* Spring Data JPA
* PostgreSQL
* Hibernate
* Bean Validation
* Global Exception Handling

The application supports:

* Post Management
* Comment Management
* Tag Management
* Post-Tag Mapping
* Search Functionality
* Pagination

---

# Base URL

```http
http://localhost:8080
```

---

# Post APIs

## Get All Posts

```http
GET /posts
```

### Response

```json
[
  {
    "id": 1,
    "title": "Spring Boot Basics",
    "author": "Lavanya"
  }
]
```

---

## Get Post By ID

```http
GET /posts/{id}
```

### Example

```http
GET /posts/1
```

---

## Create Post

```http
POST /posts
```

### Request Body

```json
{
  "title": "Spring Boot Basics",
  "excerpt": "Introduction to Spring Boot",
  "content": "Spring Boot simplifies application development.",
  "author": "Lavanya",
  "isPublished": true
}
```

---

## Update Post

```http
PUT /posts/{id}
```

### Example

```http
PUT /posts/1
```

### Request Body

```json
{
  "title": "Updated Spring Boot",
  "excerpt": "Updated Excerpt",
  "content": "Updated Content",
  "author": "Lavanya",
  "isPublished": true
}
```

---

## Delete Post

```http
DELETE /posts/{id}
```

### Example

```http
DELETE /posts/1
```

---

## Search Posts

Searches in:

* Title
* Excerpt
* Content
* Author
* Tags

```http
GET /posts/search?keyword=spring&page=0
```

---

## Paginated Posts

```http
GET /posts/page?page=0
```

### Default Page Size

```text
10 Posts
```

---

## Get Posts By Tag

```http
GET /posts/tag/{tagId}
```

### Example

```http
GET /posts/tag/1
```

---

# Comment APIs

## Create Comment

```http
POST /comments/post/{postId}
```

### Example

```http
POST /comments/post/1
```

### Request Body

```json
{
  "name": "Lavanya",
  "email": "lavanya@gmail.com",
  "comment": "Great article!"
}
```

---

## Get Comments Of A Post

```http
GET /comments/post/{postId}
```

### Example

```http
GET /comments/post/1
```

---

## Update Comment

```http
PUT /comments/{id}
```

### Request Body

```json
{
  "name": "Lavanya",
  "email": "lavanya@gmail.com",
  "comment": "Updated Comment"
}
```

---

## Delete Comment

```http
DELETE /comments/{id}
```

---

# Tag APIs

## Get All Tags

```http
GET /tags
```

---

## Get Tag By ID

```http
GET /tags/{id}
```

---

## Create Tag

```http
POST /tags
```

### Request Body

```json
{
  "name": "Spring Boot"
}
```

---

## Update Tag

```http
PUT /tags/{id}
```

### Request Body

```json
{
  "name": "Java"
}
```

---

## Delete Tag

```http
DELETE /tags/{id}
```

---

# Post-Tag APIs

## Assign Tag To Post

```http
POST /post-tags
```

### Request Body

```json
{
  "post": {
    "id": 1
  },
  "tag": {
    "id": 2
  }
}
```

---

## Get Tags Of A Post

```http
GET /post-tags/post/{postId}
```

### Example

```http
GET /post-tags/post/1
```

---

## Get Posts By Tag

```http
GET /post-tags/tag/{tagId}
```

### Example

```http
GET /post-tags/tag/1
```

---

## Remove Tag From Post

```http
DELETE /post-tags/post/{postId}/tag/{tagId}
```

### Example

```http
DELETE /post-tags/post/1/tag/2
```

---

# Validation Rules

## Post

| Field   | Validation |
| ------- | ---------- |
| title   | Required   |
| excerpt | Required   |
| content | Required   |
| author  | Required   |

---

## Comment

| Field   | Validation  |
| ------- | ----------- |
| name    | Required    |
| email   | Valid Email |
| comment | Required    |

---

## Tag

| Field | Validation |
| ----- | ---------- |
| name  | Required   |
| name  | Unique     |

---

# Global Exception Handling

Validation errors return:

```json
{
  "title": "Title is required",
  "author": "Author is required"
}
```

HTTP Status:

```text
400 Bad Request
```

---

# Database Tables

* posts
* comments
* tags
* post_tags

---

# Relationships

## Post → Comment

```text
One Post
    |
    └── Many Comments
```

## Post → Tag

```text
Post
   |
   └── PostTag
           |
           └── Tag
```

Implemented using:

```text
Many-to-Many
through post_tags table
```

---

# Technologies Used

* Java 21
* Spring Boot
* Spring Data JPA
* Hibernate
* PostgreSQL
* Maven
* Jakarta Validation
* Lombok

---

# Project Status

### Phase 1 Completed

* CRUD Operations
* Relationships
* Validation
* Search
* Pagination
* Global Exception Handling

### Upcoming

* Spring Security
* Authentication
* Authorization
* JWT
* REST API Enhancements
* Deployment
