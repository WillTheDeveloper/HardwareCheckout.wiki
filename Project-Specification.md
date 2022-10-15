# Overview

The concept and idea behind hardware checkout is that it is sort of like a library for books except it is for hardware with a few more bells and whistles because it is so cool.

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
  - A quantity count should be included to indicate available stock.
  - This number should decrease when requests are made and are made active.
- Area to view all the currently authenticated user's requests.
- Administrators area to do the following:
  - Manage all users requests
  - Manage the inventory
  - Manage the categories that are on the site
- Normal users should be able to do the following:
  - See all inventory
  - See their own requests
  - Be able to make requests for any available items
  - Track the current status of their requests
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
  - An associated category
- A request should consist of the following information:
  - The user who requested it
  - The current state of the request
  - Quantity that the user requested
- There should be some kind of category system
- An interface to view user details
  - User details (not ID)
  - A list of items they have requested
- Categories
  - Should be able to create and delete them
  - Can only delete them if there is no associated data to them
  - If it does have associated data, the data must be reassigned to another category in bulk or deleted in bulk before actions can be taken on the category.
  - Obviously you can rename them.