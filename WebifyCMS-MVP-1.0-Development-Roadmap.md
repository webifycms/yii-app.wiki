# WebifyCMS MVP 1.0 Development Roadmap

Welcome to the official development roadmap for the WebifyCMS MVP 1.0 release! This document outlines our plan to build the core features needed for the first stable, usable version of the application.

We are building this project in the open and welcome contributions. If you're interested in helping, please check our [Issues page](https://github.com/webifycms/app/issues) or feel free to open a discussion.

## MVP 1.0: Core Goals

The primary goal of the MVP 1.0 release is to deliver a solid foundation with essential Content Management System (CMS) features. By the end of this roadmap, WebifyCMS will include:

1. **User Management:** A complete system for user registration, sign-in, and role/permission assignment.
2. **Front-End Page Management:** The ability to create, edit, publish, and manage static pages (e.g., "About Us", "Contact").
3. **Blog Management:** A dedicated system for writing, categorising, and publishing blog posts.
4. **Theming:** A foundational theme system that controls the look and feel of both the admin panel and the front-end website.

## Development Plan

We are structuring the development into three main phases.

### Phase 1: Complete Core Foundations

This phase focuses on finishing the essential "in-progress" services that all other features will depend on.

* **User extension:**
  - Finalise authentication logic (sign-in, sign-up, password reset).
  - Build the admin UI for User CRUD (Create, Read, Update, Delete).
  - Implement the core logic for Roles & Permissions.
* **Admin extension:**
  - Finalise the main admin panel layout, navigation, and dashboard.
  - Ensure the User Management UI is fully integrated.

* **Theme**
  - Lock in the default admin panel theme (styling for forms, tables, buttons, etc.).
  - Build the core service that allows a "front-end" theme to be selected and render content.

### Phase 2: Build Content Features

With the admin and user systems working, we will build the primary content management features.

* **Site extension (Page Management):**
  - Define the database model for a "Page" (title, slug, content, author, status, etc.).
  - Create the admin UI for managing pages (create, edit, publish, unpublish).
  - Implement delivery controllers for:
    - **Classic Web Request:** (e.g., /my-awesome-page) renders the page using the active theme.
    - **API Delivery:** (e.g., /api/pages/<slug>) returns the page content as JSON.
* **Blog extension (Blog Management):**
  - Define database models for "Posts" and "Categories".
  - Create the admin UI for managing posts and categories.
  - Implement delivery controllers for:
    - **Classic Web Request:** (e.g., /blog and /blog/my-first-post).
    - **API Delivery:** (e.g., /api/posts) returns blog post data as JSON.

### Phase 3: Release Prep & Polish

This final phase is about ensuring quality, security, and usability before the release.

* **Permissions Integration:** Secure all admin panel sections (Pages, Blog) with the Roles & Permissions system from Phase 1.
* **End-to-End Testing:** Perform thorough testing of all user flows.
* **Documentation:** Write foundational documentation for installation, configuration, and basic usage.
* **Release MVP 1.0:** Tag and release the first official MVP!

## Proposed MVP 1.0 Timeline (by Milestone)

This provides a sequential overview of the development milestones.

### Milestone 1: Core Systems

* **Tasks:** Finalise user extension (Auth, Roles, User CRUD). Finalise admin extension (Layout, Dashboard) and integrate User UI.

### Milestone 2: Content Engine

* **Tasks:** Build theme extension (Admin theme polish, Front-end theme service). Develop site extension (Page Model, Admin CRUD, Classic web delivery, API delivery).

### Milestone 3: MVP Feature Complete

* **Tasks:** Develop blog extension (Post/Category Model, Admin CRUD, Classic web delivery, API delivery).

### Milestone 4: Release

* **Tasks:** Full system integration testing, bug fixing, and permissions lockdown. Write documentation. Release MVP 1.0.

## How to Contribute

We are actively looking for contributors! The best place to start is by visiting our [Issues page](https://github.com/webifycms/app/issues). If you have ideas for this roadmap or want to take on a specific task, please open an issue or pull request.