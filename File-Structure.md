# The directory structure is as follows:
1. [myproject](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/myproject): This directory contains main files for the project. Read home page of documentation to add required files in it.
2. [portfolio](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio): This directory is the app of the project. Mainly all the changes are done within this directory. It consists of following files:
+ ---- [models.py](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/models.py): Create model for the app. Creates table in the database for the specified fields.
+ ---- [admin.py](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/admin.py): Register your model in here.
+ ---- [forms.py](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/forms.py): Create a Form for the created model and specify which fields to use.
+ ---- [views.py](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/views.py): Create views for your models. Views are used to specify how content should be provided for display in templates.
+ ---- [urls.py](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/urls.py): Specify what url to use for created views.
3. [portfolio/migrations](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio/migrations): Migration files for the table created in database with the fields used in models.
4. [portfolio/static](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio/static): Contains all the static files(css,js,images) used in templates.
5. [portfolio/templates](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio/templates): Contains frontend or html webpages for the app.