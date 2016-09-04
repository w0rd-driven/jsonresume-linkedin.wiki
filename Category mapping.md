## Skills category mapping

`categories.json`

Array of objects grouping LinkedIn skills into broad logical categories. For instance, the `Web Development` category 
lists keywords refining that category like `"HTML5", "Javascript", "CSS"`.

Note: The `Certifications` category is reserved for the certifications section in LinkedIn.

* category -> (string) Name
* level -> (string) Skill level
* skills -> [(string)] Array of skills

Example:
```
[
  {
    "category": "Web Development",
    "level": "Intermediate",
    "skills": ["HTML5", "Javascript", "CSS", "jQuery", "Bootstrap", "Bower", "Gulp", "Node.js", "Apache", "MySQL", "PHP",
      "Slim Framework", "Laravel", "XML"]
  }
]
```
