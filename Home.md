Documentation
=================================
See the documentation at http://pythonhosted.org/django-dash/

Features and add-ons in progress
=================================
- Placeholder cell margins definable for each placeholder.
- Bootstrap 2 (Fluid) layout (see screens below).
![bootstrap2_edit_dashboard_preview](http://foreverchild.info/tmp/dash/bootstrap2_edit_dashboard_preview.jpg)

![bootstrap2_view_dashboad_preview](http://foreverchild.info/tmp/dash/bootstrap2_view_dashboad_preview.jpg)

Known bugs
=================================
The following list of issues has been solved but not yet released into the stable branch. Commit will come soon, together with other additions.

- Non-admins are not able to edit the current workspace.
- Filenames not unique in the Image plugin. If image with same name is uploaded, existing
  one is overwritten.