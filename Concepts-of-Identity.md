There are multiple concepts of identity:
- the user
  - anonymous visitor
  - the logged-in user without any special rights
  - logged-in user having site-admin role
  - and the drupal admin 
- board members

Those two identity concepts are not interlinked in any way:
- site-admins can create a board member entry without the person having an account
- if a board member has an account, it is not necessary for him/her to have site-admin rights

## Board Members
Are intended to present users the people which are taking care of DiscourseNet. Apart from a short description, the edit mask contains placeholders for role and contact.

They are all listed at https://discourseanalysis.net/board-members

## Users and their classification by roles (user, site-admin, admin)
Users can
- create/edit own events and news
- send newsletter to their events and news
- create groups, join or leave them
- send messages in the groups they belong to

Site admins can additionally
- administer normal users, at https://discourseanalysis.net/admin/people
- create/edit DN-events
- create/edit new Pages
- create/edit Board-Members
- TODO check if true: edit any event or news, send newsletters

It is possible to create more user roles with finer graded control. To avoid confusion, the need for such should be carefully inspected.