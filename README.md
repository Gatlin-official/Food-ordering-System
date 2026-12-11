# Online Food Ordering System — DevOps Module 1

**Course:** 24CS2018 — DevOps  
**Module:** 1 — Fundamentals of DevOps  
**Project:** Online Food Ordering System  
**Register number:** Replace `REGNO` in the repository name and this README with your register number.

## Project overview
An online platform that connects customers, restaurants, delivery partners, and administrators. Customers can browse menus, place orders, pay online, and track deliveries. Restaurants manage menus and prepare orders, while delivery partners complete deliveries.

## Repository contents
- `documentation/problem-statement.md` — problem analysis, users, features, and technology layers.
- `documentation/api-gateway-and-practices.md` — API Gateway responsibilities and microservices best practices.
- `documentation/architecture-comparison.md` — monolithic versus microservices comparison and recommendation.
- `diagrams/devops-workflow.png` — CI/CD workflow.
- `diagrams/monolithic-architecture.png` — monolithic architecture.
- `diagrams/microservices-architecture.png` — microservices architecture.

## Suggested technology stack
- Frontend: HTML, CSS, JavaScript (or React)
- Backend: Python Flask
- Database: SQLite for the learning prototype; PostgreSQL/MySQL for a production deployment

## Module 1 scope
This module focuses on requirements, Git/GitHub, DevOps workflow, architecture diagrams, API Gateway concepts, and architecture comparison. It does not require a working payment gateway or production deployment.

## Git commands
```bash
git init
git add .
git commit -m "Complete DevOps Module 1"
git branch -M main
git remote add origin https://github.com/USERNAME/food-ordering-devops-REGNO.git
git push -u origin main
```
If you already cloned your GitHub repository, do not run `git init` or `git remote add origin` again. Copy these files into the cloned repository, then run:
```bash
git add .
git commit -m "Add Module 1 project work"
git push origin main
```
