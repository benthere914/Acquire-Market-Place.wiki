# Acquire

## By Benjamin Rose

## Table of contents
   * Acquire at a glance
   * Application Architexture & Technologies Used
   * Frontend Overview
   * Backend Overview
   * Conclusion & Next Steps
  
# Acquire At A Glance
Acquire is a fullstack app that allows the user to find items for sale, list items for sale and message other users who the user is interested in doing business with.
 

# Application Architexture
As mentioned before, Acquire is a fullstack application.
   * Backend Server - Python Flask
   * Database - SQLAlchemy
   * Frontend - React Redux
   * Styling - Custom Css

![image](https://user-images.githubusercontent.com/8016326/142907347-cd44b06d-6814-439f-851b-608bf30c9471.png)


# Frontend Overview
## React

Acquire utilized react for its frontend, making use of props, hooks and countless other technologies provided by react. React allowed the process of creating the site to be much more efficient.

## Redux 

Acquire utilized redux for its state management on the frontend, making use of reducers, action creators, and custom thunks. Redux made the majority of all API calls to the backend, and stored all major, immediately needed data. 

# Backend Overview

## Flask 
The Flask server was chosen for ease of use with a supported ORM. The Flask server consists of different routes that perform CRUD operations to the database.

## Postgresql 
Postgresql was chosen as the SQL language and is managed by SQLAlchemy and Alembic.

## Seed Data
Taking advantage of Alembic, The database was seeded with both custom data and data generated via a Faker package.


# Styling

## CSS 
Custom CSS was used for the styling of this project. 
Properties used frequently:
   * Position
      * relative
      * absolute
      * fixed
   * Display
      * flex
      * grid
   * custom scroll bars
   * animations and effects

# Conclusion and Next Steps

Acquire was a blast to create and I look forward to managing it in the future.
There are some features that I plan on implementing in the future 
   * WebSockets for realtime messaging
   * AWS for photo upload
   * Friends and following
   * Comments and likes
   * Friends Feed
   * Responsive styling 
   * Conversion to mobile app with React-Native
