# Roles
Colleague is a relation between two employees that work on same project
## Employee
 + view own profile
 + view own projects
 + view own review detail
 + add response to review of me
 + view project detail
 + view project collaborators
 + add project review (closeup or intermediate)
 + view every employee detail
 + view reviews for every employee
 + add review to colleague
 + express (dis)aggreement with other review

## Supervisor
 + approve reviews with publishing consequence
 + add conclusion or outcome to reviews
   - close review with conclusion?
 + manage projects - assign employees, view/print project profile
 + view/print employee profile

## Administrator
 + set up AD connection to get employeees
 + manage employees - add?, edit, remove?
 + manage supervisors - add, edit, assign employees, remove
 + manage projects - add/edit/remove

# Services
 + POST /users
 + GET /projects
 + POST /api/projects
 + PUT /api/projects/{projectId}