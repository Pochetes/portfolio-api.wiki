Contains information about my personal life such as my full name, email, contact links, skills, interests and a brief description about me.

# Methods

## Info
- `GET` **/personal/info** --> Retrieves the main details about me: full name, email and description
- `PUT` **/personal/info** --> Updates the main details about me (should only be the description)

### Sample API Response
```json
{
    "firstName": "Roberto",
    "lastName": "Martinez",
    "email": "robertomiguel2001@gmail.com",
    "description": "I am a sophomore at ...",
}
```


## Interests
- `GET` **/personal/interests** --> Retrieves my favorite topic of interests.
- `GET` **/personal/interests/{ interestId }** --> Retrieves one of my many topic of interests.
- `PATCH` **/personal/interests/{ interestId }** --> Updates the specific topic of interest and/or image

### Sample API Response
```json
    "interests": [
        {
            "id": 1,
            "topic": "AI",
            "image": "<link_to_image>"
        },
        {
            "id": 2,
            "topic": "Innovation",
            "image": "<link_to_image>"
        },
        {
            "id": 3,
            "topic": "Blockchain",
            "image": "<link_to_image>"
        },
        {
            "id": 4,
            "topic": "Venture Capital",
            "image": "<link_to_image>"
        }
    ],
```

## Skills
- `GET` **/personal/skills** --> Retrieves all of my technical skills.
- `GET` **/personal/skills/{ skillId }** --> Retrieves one of my many technical skills.
- `POST` **/personal/skills** --> Creates a new technical skill.
- `DELETE` **/personal/skills/{ skillId } --> Deletes a specific technical skill

### Sample API Response
```json
    "skills": [
        {
            "id": 1,
            "topic": "Python", 
            "image": "<link_to_image>"
        }, 
        {
            "id": 2,
            "topic": "C", 
            "image": "<link_to_image>"
        }, 
        {
            "id": 3,
            "topic": "Javascript", 
            "image": "<link_to_image>"
        }
    ],
```

## Contact
- `GET` **/personal/contact** --> Retrieves all my points of communication.
- `GET` **/personal/contact/{ contactId }** --> Retrieves a specific point of communication.
- `POST` **/personal/contact** --> Creates a new point of communication.

### Sample API Response
```json
    "contact": [
        {
            "id": 1,
            "title": "Twitter",
            "link": "<link_to_social>"
        },
        {
            "id": 2,
            "title": "Github",
            "link": "<link_to_social>"
        },
        {
            "id": 3,
            "title": "LinkedIn",
            "link": "<link_to_social>"
        }
    ]
```