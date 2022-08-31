# Overview

*wip*

# Suggested frameworks

- Laravel
- Redwood JS
- Ruby on rails

# Suggested tools

- Docker
- Jetbrains IDE
  - Suggested plugins:
    - Laravel IDEA

Not allowed to use "WordPress".

# Suggested database engines

- MySQL
- Postgres (Really easy to setup in docker)

# Suggested styling

- Tailwind CSS

# Features

- Authentication system or some way to identify each user's request.
- Way to register and login.
- Area to view all the available inventory.
- Area to view all of the currently authenticated user's requests.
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