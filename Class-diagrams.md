# Class diagrams
This wiki page contains multiple class diagrams displaying different information about the newsletter system.

These are the following diagrams:
- **Conceptual diagram** - ...
- **Conceptual diagram with contexts** - ...
- **Design diagram** - ...

## Conceptual diagram
This section contains a conceptual class diagram detailing a static structure of the system.
```mermaid
---
title: Newsletter conceptual class diagram
---
classDiagram
class Newsletter {
	Id
	Name
	Description
	DateAdded
	DateUpdated
	ConcurrencyStamp
}

class NewsletterSubscriptions {
	Id
}

Newsletter "1" -- "0..*" NewsletterSubscriptions : Has

class Subscriber {
	Id
	Email
	DateAdded
}

NewsletterSubscriptions "1" -- "1..*" Subscriber : Has

class Post {
	Id
	Title
	Content
	PublishingDate
	DateAdded
	DateUpdated
	ConcurrencyStamp
}

class PostState {
	Draft
	Published
}
<<enumeration>> PostState

class Editor {
	Id
	Email
	UserName
	PasswordHash
	PasswordSalt
	DateAdded
	DateUpdated
	ConcurrencyStamp
}

class PasswordResetToken {
	Id
	PublicId
	ExpirationDate
	DateAdded
}

Newsletter "0..*" -- "1" Editor : Is managed by
Newsletter "1" -- "0..*" Post : Has many
Post -- PostState : Is of
PasswordResetToken "0..*" -- "1" Editor : Is for
```

## Conceptual diagram with contexts

## Design diagram
