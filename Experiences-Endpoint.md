Contains information about my work experiences including where I worked at, for how long and my position thereof.

# `/experiences` Methods

- `GET` /experiences --> Retrieves all my experiences.
- `GET` /experiences/{ experienceId } --> Retrieves one specific experience of mine.
- `POST` /experiences --> Creates a new experience of mine.
- `PATCH` /experiences/{ experienceId } --> Updates an existing experience by id.
- `DELETE` /experiences/{ experienceId } --> Deletes an existing experience by id.
Sample API Response
```json
{
    "experiences": [
        {
            "id": 1,
            "company": "Meta Platforms Inc.",
            "position": "Software Engineer Intern",
            "dateStarted": "June 2021",
            "dateEnded": "August 2021",
            "image": "<link_to_image>"
        },
        {
            "id": 2,
            "company": "Libery Mutual Insurance",
            "position": "Software Engineer Intern",
            "dateStarted": "June 2021",
            "dateEnded": "August 2021",
            "image": "<link_to_image>"
        },
        {
            "id": 3,
            "company": "Florida International University",
            "position": "Research Assistant - DaMRL",
            "dateStarted": "June 2021",
            "dateEnded": "August 2021",
            "image": "<link_to_image>"
        }
    ]
}
```