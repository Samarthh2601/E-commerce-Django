# E-commerce Django

**A full-stack marketplace built with Django.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

## Overview

E-commerce Django is a full-stack, multi-user marketplace that enables users to list, discover and sell products through a unified web platform.

Built using Django, the application combines user authentication, product management, category-based browsing and wishlist functionality. The project follows a modular architecture, separating authentication and marketplace operations into independent Django applications for improved maintainability and extensibility.

## Features

### User Authentication

- User registration and login.
- Session-based authentication.
- Personalised user experience.
- Authentication-dependent functionality.

### Product Management

- Create and publish product listings.
- Display product images, descriptions and pricing.
- Dynamically generated product detail pages.
- Seller information associated with product listings.

### Category-Based Browsing

Browse products across multiple categories, including:

- Cars
- Phones
- Laptops
- Electronics
- Furniture
- Clothing
- Books
- Appliances

### Wishlist

- Save products for future reference.
- Maintain personalised product collections.
- Associate saved products with individual user accounts.

### User Interface

- Bootstrap-based frontend.
- Dynamic content rendering using Django templates.
- Reusable navigation and interface components.
- Consistent styling across application pages.

## Tech Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Django |
| Frontend | HTML5, CSS3, Bootstrap |
| Template Engine | Django Template Language |
| Database Management | Django ORM |
| Authentication | Django Authentication System |
| Version Control | Git & GitHub |

## Project Structure

```text
E-commerce-Django/
├── auth_app/             # User authentication and account management
├── ecomm_app/            # Products and marketplace functionality
├── ecommerce_project/   # Project configuration and URL routing
├── .gitignore
├── manage.py             # Django management utility
└── README.md
```

## Architecture

The application follows Django's Model-View-Template (MVT) architectural pattern.

```mermaid
flowchart TD
    A[User / Browser] --> B[Django URL Dispatcher]
    B --> C[Authentication App]
    B --> D[E-commerce App]
    C --> E[Django ORM]
    D --> E
    E --> F[(Database)]
    C --> G[Django Templates]
    D --> G
    G --> H[HTML / CSS / Bootstrap]
    H --> A
```

### Application Responsibilities

| Application | Responsibility |
|---|---|
| `auth_app` | User authentication and account-related operations |
| `ecomm_app` | Product listings, categories, seller information and wishlists |
| `ecommerce_project` | Application settings and URL configuration |

This separation of responsibilities keeps the codebase organised and allows individual components to be maintained independently.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Samarthh2601/E-commerce-Django.git
cd E-commerce-Django
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
```

Activate the virtual environment.

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install django pillow
```

Install any additional dependencies required by the project.

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Create a superuser (optional)

```bash
python manage.py createsuperuser
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open the application in your browser:

```text
http://127.0.0.1:8000/
```

The Django administration panel is available at:

```text
http://127.0.0.1:8000/admin/
```

## Technical Highlights

- Full-stack web application development using Django.
- Modular application architecture.
- Relational database modelling using Django ORM.
- User authentication and session management.
- Dynamic URL routing and server-side rendering.
- Product image handling.
- User-specific data management.
- Reusable frontend components.

## Future Enhancements

- [ ] Advanced product search and filtering.
- [ ] Shopping cart and checkout system.
- [ ] Payment gateway integration.
- [ ] Product reviews and ratings.
- [ ] Order management and tracking.
- [ ] Seller analytics dashboard.
- [ ] REST API integration.
- [ ] Automated testing and production deployment.

## Contributing

Suggestions, bug reports and contributions are welcome. Feel free to open an issue or submit a pull request.

## Author

**Samarth Dhir**

[GitHub Profile](https://github.com/Samarthh2601)

---

*Connecting buyers and sellers through a simple digital marketplace.*
