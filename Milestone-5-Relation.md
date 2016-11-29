# Relations

Every member has completed the basic insert-delete-update-select operations of at least one entity. The wiki contains screenshots of the application regarding these operations.

# Emre Eroglu

# Emin Mastizada

Created user_followers table for ManyToMany relationship between followers (users)

Added list of last registered users (limit=10) to homepage:
![homepage](https://raw.githubusercontent.com/itucsdb1630/itucsdb1630/master/static/emin/milestone5/home-users.png)

Follow button in profile pages:
![profile-page](https://raw.githubusercontent.com/itucsdb1630/itucsdb1630/master/static/emin/milestone5/user-follow.png)

After follow (Ajax):
![followed-user](https://raw.githubusercontent.com/itucsdb1630/itucsdb1630/master/static/emin/milestone5/user-after-follow.png)

And auto dismissable warnings (hides after 5 seconds):
![warning](https://raw.githubusercontent.com/itucsdb1630/itucsdb1630/master/static/emin/milestone5/user-after-follow.png)

* Status codes from follow json view:

  - 201: Followed
  - 202: Already following
  - 403: Follow not allowed (own profile)
  - 404: User not found

* Follow requests are using jquery `$.ajax()` to make all process in same page without need to reload page.

# Memduh Gokirmak

# Onur Can Carkci

# Seda Bilgin
- Contact Admin page comment "show"
![show](https://s12.postimg.org/iu0qfnje5/image.jpg)
![show1](https://s22.postimg.org/d50xrahlt/image.jpg)

- Contact Admin page comment "add" 
![add](https://s22.postimg.org/rboazounl/image.jpg)
