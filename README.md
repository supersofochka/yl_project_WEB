# Online clothing store (Flask)

A small web application that simulates an online clothing store, built as the **final project of the
web development module at Yandex Lyceum** (April 2021). Users can register and log in, browse the catalogue,
choose quantities in the basket and fill in an order form.

The interface is in Russian.

## Features

- **Registration and login** with server-side form validation (Flask-WTF); passwords are stored as hashes (Werkzeug)
- **User database** in SQLite, accessed through SQLAlchemy models
- **Catalogue** of four products with photos and prices
- **Basket**: the user enters a quantity for each product, and the order page shows the total price
- **Order form**: name, phone number, date of birth and delivery address, followed by a confirmation page

## Tech stack

Python · Flask · Flask-WTF / WTForms · SQLAlchemy · SQLite · Jinja2 templates · Bootstrap

## Running the app

```bash
pip install -r requirements.txt
python main.py
```

Then open http://localhost:5000 in a browser. The database `db/users.db` contains a few test accounts;
you can also create a new one on the registration page.

In 2021 the app was deployed on Heroku (see `Procfile`); that deployment is no longer online.

## Project structure

```
main.py            routes of the web application
db_products.py     script that creates the product database
data/              SQLAlchemy models (users, products) and database session
forms/             registration and login forms
templates/         HTML pages (Jinja2)
static/products/   product photos
db/                SQLite databases
presentation/      project brief, explanatory note and slides (in Russian)
```

## Limitations

This is a learning project, and some parts are simplified:

- the basket total is stored in a single global variable, so it is shared by all users and is not reset between orders;
- logging in checks the password but does not create a user session, so the catalogue and basket are also reachable without logging in;
- the catalogue is written directly in the HTML templates; the product database is created but not yet used by the pages;
- the data entered in the order form is not saved.

## Context

Final project of the web development module of the Yandex Lyceum programming course (2021).
The course was taught in English.

## Author

Sofiia Salikhova
