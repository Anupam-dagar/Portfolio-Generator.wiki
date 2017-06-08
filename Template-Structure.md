# Template structure is as follows:
1. All the css, js and images are stored in [portfolio/static](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio/static) directory.
2. [templates](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio/templates) directory has 2 sub-directories,  
+ ----[portfolio](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio/templates/portfolio): Contains the main pages for the app.
+ ----[registration](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio/templates/registration): Contains the pages required for registration.
# File Structure:
1. [portfolio](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio/templates/portfolio):  
+ ----[base.html](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/templates/portfolio/base.html): Contains the doctype, head, body and is extended to every other template in the start. All other templates are a block content which is present in base.html
+ ----[home.html](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/templates/portfolio/home.html): This is the homepage for the app.
+ ----[details.html](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/templates/portfolio/details.html): This is the form which ask for the details of the user and portfolio is generated on the basis of data provided here.
+ ----[display.html](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/templates/portfolio/display.html): This is the final result of app, portfolio generated is diplayed through this file.
2. [registration](https://github.com/Anupam-dagar/Portfolio-Generator/tree/master/portfolio/templates/registration):  
The filename describes the work of template but 2 templates are of utmost importance:
+ ----[login.html](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/templates/registration/login.html): Login form for the user.
+ ----[registration_form.html](https://github.com/Anupam-dagar/Portfolio-Generator/blob/master/portfolio/templates/registration/registration_form.html): Registration form for the user. 