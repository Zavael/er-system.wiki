# Roles
Colleague is a relation between two employees that work on same project
## Employee
 + view own profile
 + view own projects/details
   - view project collaborators
   - view project reviews
 + view own reviews/details
 + add defending response to review of me
 + add project review (closeup or intermediate, req. participation)
 + view every employee detail
 + view public reviews for employees
 + add review to colleague (req. collegue?)
 + express (dis)aggreement with other review

## Supervisor
 + approve reviews with publishing consequence
 + add conclusion or outcome to reviews
   - close review with conclusion?
 + manage projects - assign employees, view/print project profile/reports/stats
 + view/print employee profile/reports/stats

## Administrator
 + set up AD connection to get employeees
 + manage employees - add?, edit, remove?
 + manage supervisors - add, edit, assign employees, remove
 + manage projects - add/edit/remove, verify project added by supervisor?

# Services
 + POST /users
 + GET /projects
 + POST /api/projects
 + PUT /api/projects/{projectId}