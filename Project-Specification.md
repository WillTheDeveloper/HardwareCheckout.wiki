# Overview

*wip*

# Suggested frameworks

- Laravel (Full Stack)
- Redwood JS (Full Stack)
- Ruby on rails (Full Stack)
- VueJS and any preferred backend (Front end)
- React (Front end)

Not allowed to use "WordPress".

# Suggested tools

- Docker
- Jetbrains IDE (Changes depending on the framework language)
  - PhpStorm (Laravel)
  - IntelliJ (RedwoodJS, VueJS)
  - RubyMine (Ruby on Rails)
  - Visual Studio Code (Bad debugging compared to jetbrains)
  - Suggested plugins:
    - Laravel IDEA
  - Tools for database management:
    - DataGrip (Part of jetbrains suite)
    - TablePlus

# Suggested database engines

- MySQL
- Postgres (Really easy to set up in docker)
- SQLite

# Suggested styling

- Tailwind CSS

# Features

- Authentication system or some way to identify each user's request.
- Way to register and login.
- Area to view all the available inventory.
- Area to view all the currently authenticated user's requests.
- Administrators area to do the following:
  - Manage all users requests
  - Manage the inventory
  - Manage the categories that are on the site
- Each inventory item should have several states when a request is made:
  - Active: The user has collected the items
  - Pending: The request is pending approval
  - Declined: The request has been denied
  - Late: The item is required to be returned and is marked late
  - Accepted: The request has been received and has been accepted, must be collected now.
  - Returned: The item has been returned
- An inventory item should have information such as:
  - Name of the item
  - Maybe an image link or URL
  - Description or additional information
  - Quantity that are available in stock
- A request should consist of the following information:
  - The user who requested it
  - The current state of the request
  - Quantity that the user requested