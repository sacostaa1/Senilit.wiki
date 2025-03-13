## **3.1 External Interfaces** 
Frontend: Bootstrap 5, CSS3, JavaScript. <br>
Backend: Django 5.1, Python 3.11, Pillow. <br>
Database: PostgreSQL. 


## **3.2 Functions**
User authentication (university email required). <br>
Create, edit, and delete ads. <br>
Filter ads by category, price, and date. <br>
Two display modes: Classic and Corkboard.


## **3.3 Usability Requirements**
Mobile-first responsive design. <br>
Intuitive UI with easy navigation. <br>
Accessibility compliance (WCAG 2.1 standards).


## **3.4 Performance Requirements**
Fast loading time (<2s for main pages). <br>
Optimized database queries for high efficiency.<br>
Secure user authentication with JWT.


## **3.5 Logical Database Requirements**
PostgreSQL database with structured relations:<br>
Users: ID, Name, Email, Role.<br>
Ads: ID, Title, Description, Category, Price, Date, OwnerID.<br>
Categories: ID, Name.<br>
Pinned Ads: UserID, AdID.<br>


## **3.6 Design Constraints**
License: MIT License (open-source). <br>
Hosting: Namecheap servers.<br>
Security: Encrypted passwords, HTTPS enforced.