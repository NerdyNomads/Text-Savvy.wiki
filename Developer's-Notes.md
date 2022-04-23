### Architecture

- The architecture diagram for the project can be found [here](https://github.com/NerdyNomads/COMP4350-Project/blob/develop/COMP_4350_Architecture.png).

### Tools and Technologies

- To see the tools and technologies we use, see our [wiki page](https://github.com/NerdyNomads/COMP4350-Project/wiki/Project-Proposal#technologies).

### Installation

- For tutorials on how to run the project locally, check out both `README.md` for [`backend/`](https://github.com/NerdyNomads/Text-Savvy/tree/develop/back-end#text-savvy-server) and [`frontend/`](https://github.com/NerdyNomads/Text-Savvy/tree/develop/front-end#text-savvy-web-application-and-extension).

### Project Organization
```
Text-Savvy/
└── docs/
└── front-end/
   ├── public/
   ├── src/ 
   └── __tests__/
└── back-end/
   ├── persistence/ 
         └── models/  
   └── __tests__/
```

### Branching Rules

```
[name-inititials]/[issue-type]/[high-level-description-of-branch]
```

- eg. `AB/docs/edit-project-description`

| Name       | Description                                                      |
| ---------- | ---------------------------------------------------------------- |
| `feat`     | use this when changes are related to a development of a feature. |
| `bug`      | use this when fixing issues                                      |
| `docs`     | use this when changes are documentation related                  |
| `refactor` | use this when refactor the code base                             |

### Coding Standards


1. **Destruct your props:** 
    - More than 2 properties from an object been used in the same place should be destructed.
2. **Order of imports:** 
    - [1] built-in libraries
    - [2] third-party libraries
    - [3] local imports
3. **Use React functional components:** 
    - see the difference between Functional components and Class components [here](https://reactjs.org/docs/components-and-props.html).
4. **Do not use inline styles:** 
    - Define your styling code to another file.
5. **Use title case for components and model objects:** 
    - For example, `ThisIsATitleCase`.
6. **Use Camel case for endpoint files**
    - For example, `thisIsACamelCase`
7. **Use dash formatting for CSS classes**
    - For example, `this-is-a-css-class`
8. **Use searchable names:**

   **Bad:**
   ```
   setTimeout(doSomething, 86400000);
   ```
   **Good:**
   ```
   const DAY_IN_MILLISECONDS = 86400000;
   setTimeout(doSomething, DAY_IN_MILLISECONDS);
   ```