# Django Blog Project with Data Structures

This project consists of two parts: a Django blog application and Python implementations of basic data structures.

## Part 1: Django Blog

A fully functional blog with CRUD operations for posts, authentication, and modern styling.

### Features
- Post model with title, content, author, and created_at
- Full CRUD: Create, Read, Update, Delete posts
- Authentication: Only authenticated users can create, update, or delete posts
- Clean, modern styling with bright, inviting colors

### Setup
1. Install dependencies: `pip install django`
2. Run migrations: `python manage.py migrate`
3. Create superuser: `python manage.py createsuperuser`
4. Run server: `python manage.py runserver`

### Usage
- Visit http://127.0.0.1:8000/ to view posts
- Login at /accounts/login/
- Create posts at /create/
- Edit/delete your own posts

## Part 2: Data Structures

### Stack
- `is_empty()`: Check if stack is empty
- `push(item)`: Add item to stack
- `pop()`: Remove and return top item
- `peek()`: Return top item without removing
- `size()`: Return number of items

### Queue
- `is_empty()`: Check if queue is empty
- `enqueue(item)`: Add item to queue
- `dequeue()`: Remove and return front item
- `size()`: Return number of items

### Singly Linked List
- `insert_at_end(data)`: Insert node at end
- `insert_at_beginning(data)`: Insert node at beginning
- `delete(data)`: Delete node with given data
- `traverse()` / `display()`: Print the list"# 114-F" 
