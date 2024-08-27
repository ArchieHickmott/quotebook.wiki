# Quotebook Wiki

The quotebook is a website where users can submit quotes. With the idea being that if somebody says something funny they can pull out their browser and enter a quote into the database. Along with that there is functionality for a chatroom and an admin portal.

This wiki will contain most of the technical documentation for the quotebook as well a general UI guide.

## Technical Overview
The backend of the website is built using pythons' Flask web framework. One key thing to note is that the backend takes heavy use of flask's "blueprints" feature, each blueprint having it's own directory. This leads to directories that have only one script that contains any meaningful code. This was done to allow the app to grow if it ever reaches a larger scale.
### File Tree
This file tree only shows html templates and python scripts
```
__init__.py
__main__.py
config.py
errors.py
accounts\
    __init__.py
    accounts.py
    templates\
        account_page.html
        login.html
        register.html
admin\
    __init__.py
    admin.py
    templates\
        admin.html
        portal.html
        quotes.html
        reports.html
        security.html
        users.html
chat\
    __init__.py
    chat.py
    templates\
        chat.html
quotes\
    quotes\__init__.py
    quotes\quotes.py
    templates\
        quotes\templates\all.html
        quotes\templates\quote.html
        quotes\templates\search.html
        quotes\templates\submit.html
templates\
    templates\_utils.html
    templates\error.html
    templates\landing.html
    templates\template.html
utils\
    utils\__init__.py
    utils\crypt.py
    utils\databaseManager.py
    utils\logger.py
    utils\quoteManager.py
    utils\userManager.py
```

