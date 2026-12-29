# Cars: My First Rails App

A small CRUD app to add, view, edit and delete cars. I built it to learn the basics of Ruby on Rails.

## What it covers

- RESTful routes and controllers
- Active Record model with migrations
- ERB views with shared partials
- HTML and JSON responses
- Strong parameters

## Tech stack

Ruby 3.3.8, Rails 7.2, SQLite, Hotwire

## Run locally

```bash
git clone https://github.com/adarsh045/my_first_rails_app.git
cd my_first_rails_app
bundle install
bin/rails db:setup
bin/rails server
```

Then open http://localhost:3000/cars.
