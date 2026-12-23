# Book Store - Multi-Cloud Demo

Demo project for the **Multi-Cloud Platform**. Same Book Store deployed to AWS, Azure and GCP.

**Platform Repo:** https://github.com/Iliyas-Shaik03/multi-cloud-platform  
**Live Dashboard:** https://iliyas-shaik03.github.io/multi-cloud-platform/dashboard.html

## Author
Iliyas Ahamed

## Features
- Premium dark store UI with search and category filter
- 8 books with rating, price and discount
- Cart drawer and checkout
- Toast shows which cloud served each action

## Task Routing
| Action | Served By |
|---|---|
| Browse, Search, Checkout | AWS |
| Login, Add to Cart | Azure |
| Rating, Live Count, Recommendations | GCP |

## Multi-Client Support
Share the Book Store link with many people. Every visitor is counted live on the Dashboard using Firebase presence heartbeat. Active clients, cloud counts and traffic pie update in real time.

## Tech Stack
HTML, CSS, JavaScript, Firebase Realtime Database