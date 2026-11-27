```mermaid
erDiagram
    USERS ||--o{ ISSUES : authorId
    USERS ||--o{ EVENTS : createdBy

    USERS {
        string id
        string name
        number age
        string purok
        string role
        string committee
        string username
        string password
        boolean verified
        string createdAt
    }

    ISSUES {
        string id
        string text
        string category
        string purok
        string authorId
        string authorName
        array upvotes
        string createdAt
    }

    PROJECTS {
        string id
        string title
        string category
        string area
        number budget
        string budgetRange
        string source
        string status
        string issueText
        string createdAt
    }

    EVENTS {
        string id
        string name
        string date
        string venue
        string notes
        array attendees
        string createdBy
    }

    ANNOUNCEMENTS {
        string id
        string title
        string body
        string authorName
        string createdAt
    }

    ACTIVITIES {
        string id
        string title
        string committee
        string date
        string status
    }
```
        string notes
        string authorName
    }
