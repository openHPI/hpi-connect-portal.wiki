**There are the following general roles:**
- **admin** (id: 3; level: 3)
- **staff** (id: 2; level: 2)
- **student** (id: 1; level: 1)

Additionally, staff has a subcategory 'deputy'. There is one for each chair. This might be realized with a simple boolean value, but can also be a 'real' role.

_Note that the following definition is positive-only, meaning: If something is not mentioned, it is not available to the user-group. E.g. students cannot view the students-overview page, thats why it is not mentioned ;)._

**all** roles can do the following:
- View Job offers, chairs (via dropdown)
- sort, search and filter job offers
- login and logout
- they have a profile which they can edit, they cannot edit the profile of others (and a thumbnail of the profile picture is shown in the navbar)
- can contact the staff member who is resonsible for a job offer via a contact button

**students:**
- can apply for each open job once
- can view the profile of a staff member (public profile = profile with all the information the owner off the profile wants to be shown)

**staff:**
- are associated to a chair
- can create, edit, delete, reopen and mark as completed job offers for their chairs
- see students working on a job in a listing on the job-details page
- can view the profile of a student and staff member
- can view the students who applied for a job offer of their chair
- can view and sort/search/filter a students-overview page

**staff who is responsible for a job offer:**
- can give the responsibility for this job offer to another staff of his chair
- can accept and decline applying students

**deputy (special staff):**
- can accept and decline job offers that are created in his chair (but are not running yet) 
- can give this role to another staff of the chair, this will demote the deputy to staff (so that there is only one deputy per chair)
- can promote a student to a staff of his chair
- can remove a staff of his chair from the website.

**admin** is allowed to do everything thats listed above, plus:
- can change roles of users of the HiWi-Portal
- can give a staff member the 'deputy' ability (basically sets a boolean to true)
- can view the additional admin pages (students, wimi and chair overview)
- can CRUD chairs
- can promote a student to be the deputy of a chair
