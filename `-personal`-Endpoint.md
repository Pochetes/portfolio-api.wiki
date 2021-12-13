Contains information about my personal life such as my full name, email, contact links, skills, interests and a brief description about me.

## Info
- `GET` **/personal/info** --> Retrieves the main details about me: full name, email and description
- `PUT` **/personal/info** --> Updates the main details about me (should only be the description)

## Interests
- `GET` **/personal/interests** --> Retrieves my favorite topic of interests.
- `GET` **/personal/interests/{ interestId }** --> Retrieves one of my many topic of interests.
- `PATCH` **/personal/interests/{ interestId }** --> Updates the specific topic of interest and/or image

## Skills
- `GET` **/personal/skills** --> Retrieves all of my technical skills.
- `GET` **/personal/skills/{ skillId }** --> Retrieves one of my many technical skills.
- `POST` **/personal/skills** --> Creates a new technical skill.
- `DELETE` **/personal/skills/{ skillId } --> Deletes a specific technical skill

## Contact
- `GET` **/personal/contact** --> Retrieves all my points of communication.
- `GET` **/personal/contact/{ contactId }** --> Retrieves a specific point of communication.
- `POST` **/personal/contact** --> Creates a new point of communication.