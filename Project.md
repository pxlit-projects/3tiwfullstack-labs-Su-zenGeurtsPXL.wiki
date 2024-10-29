# Case
### Micro services
- Employee service &rarr; Management of employees
- Department service &rarr; Management of employees and departments
- Organization service &rarr; Management of employees, departments and organizations
- Notificatie service &rarr; Sending out notifications

### Architecture
![image](https://github.com/user-attachments/assets/271b6647-757a-4139-9e84-e0616f6173b4)

### Domain Classes
![image](https://github.com/user-attachments/assets/8d5b1dfe-dbe8-4f82-8e53-40b985a63679)

### Endpoints
- Employee
    - `@PostMapping` &rarr; add 
    - `@GetMapping("/{id}")` &rarr; findById
    - `@GetMapping` &rarr; findAll 
    - `@GetMapping("/department/{departmentId}")` &rarr; findByDepartment
    - `@GetMapping("/organization/{organizationId}")` &rarr; findByOrganization

- Departments
    - `@PostMapping("/")` &rarr; add
    - `@GetMapping("/{id}")` &rarr; findById
    - `@GetMapping("/")` &rarr; findAll
    - `@GetMapping("/organization/{organizationId}")` &rarr; findByOrganization
    - `@GetMapping("/organization/{organizationId}/with-employees")` &rarr; findByOrganizationWithEmployees

- Organization
    - `@GetMapping("/{id}")` &rarr; findById
    - `@GetMapping("/{id}/with-departments")` &rarr; findByIdWithDepartments
    - `@GetMapping("/{id}/with-departments-and-employees")` &rarr; findByIdWithDepartmentsAndEmployees
    - `@GetMapping("/{id}/with-employees")` &rarr; findByIdWithEmployees

- Notification
