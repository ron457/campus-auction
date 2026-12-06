# Campus Auction Platform
 
A full-stack web application that lets KIIT students buy and sell campus items through auctions, with competitive bidding, automatic winner selection and email notifications.
 
**Live demo status:** The frontend is hosted at https://campus-auction-kiit.netlify.app/, but the backend (Railway free tier) is currently paused, so auctions do not load. See the [screenshots](#screenshots) for the full flow, or run it locally using the steps below.
 
## Features
 
- User registration and login with JWT authentication
- Create, view, update and delete auctions
- Real-time countdown timers for active auctions
- Competitive bidding with server-side validation
- Automatic winner detection when an auction ends
- Email notification to the winning bidder
- Responsive UI built with Bootstrap 5
- Auto-refresh polling every 30 seconds
- Animated winner announcement modal
 
## Tech Stack
 
**Backend**
- Java 17
- Spring Boot 4.0.1
- Spring Data JPA with Hibernate
- Spring Security (JWT authentication)
- MySQL (production), H2 (development)
- Maven
- Lombok
- Bean Validation for input validation
 
**Frontend**
- HTML5, CSS3, JavaScript
- Bootstrap 5
- Fetch API for REST calls
 
**Tools and deployment**
- Git and GitHub
- Postman for API testing
- VS Code
- Railway (backend), Netlify (frontend)
 
## Project Structure
 
```
campus-auction/
├── src/
│   └── main/
│       ├── java/com/kiit/campus_auction/
│       │   ├── config/         # CORS and security configuration
│       │   ├── controller/     # REST API endpoints
│       │   ├── dto/            # Request and response DTOs
│       │   ├── model/          # JPA entities (User, Auction, Bid)
│       │   ├── repository/     # JPA repositories
│       │   └── service/        # Business logic layer
│       └── resources/
│           ├── application.properties
│           └── static/
├── frontend/
│   ├── css/                    # global.css, navbar.css, style.css
│   ├── js/                     # api.js, auctions.js, create-auction.js, login.js,
│   │                           # myactivity.js, navbar.js, profile.js, register.js
│   └── *.html                  # HTML pages
├── pom.xml
└── README.md
```
 
## Database Schema
 
**User**: id, username, email, password (hashed), created_at
 
**Auction**: id, title, description, base_price, current_price, start_time, end_time, status, seller_id, winner_id, created_at
 
**Bid**: id, auction_id, bidder_id, amount, timestamp
 
Relationships:
- User to Auction: one-to-many (as seller)
- User to Auction: one-to-many (as winner)
- User to Bid: one-to-many (as bidder)
- Auction to Bid: one-to-many
 
## API Endpoints
 
**Authentication**
- `POST /api/auth/register` registers a new user
- `POST /api/auth/login` logs in and returns a JWT
- `GET /api/auth/profile` returns the current user's profile
 
**Auctions**
- `GET /api/auctions` lists active auctions
- `GET /api/auctions/{id}` gets an auction by ID
- `POST /api/auctions` creates an auction
- `PUT /api/auctions/{id}` updates an auction
- `DELETE /api/auctions/{id}` deletes an auction
- `GET /api/auctions/my` lists the user's own auctions
 
**Bids**
- `GET /api/bids/auction/{id}` lists all bids for an auction
- `POST /api/bids` places a bid
- `GET /api/bids/my` shows the user's bid history
 
## Running Locally
 
**Prerequisites:** Java 17+, Maven 3.6+, MySQL 8.0+
 
1. Clone the repository:
```bash
git clone https://github.com/ron457/campus-auction.git
cd campus-auction
```
 
2. Create the MySQL database:
```sql
CREATE DATABASE campus_auction;
```
 
3. Update `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/campus_auction
spring.datasource.username=YOUR_DB_USER
spring.datasource.password=YOUR_DB_PASSWORD
spring.jpa.hibernate.ddl-auto=update
server.port=8080
```
 
4. Run the backend (it starts at http://localhost:8080):
```bash
mvn clean install
mvn spring-boot:run
```
 
5. Run the frontend, either by opening `frontend/index.html` in a browser, or with a simple server:
```bash
cd frontend
python -m http.server 3000
```
   Make sure `frontend/js/api.js` points to the backend, for example:
```javascript
const API_BASE_URL = "http://localhost:8080";
```
 
## Testing
 
The API was tested manually with Postman, covering:
- Registration, login and JWT-protected endpoints
- Create, read, update and delete operations for auctions
- Bid validation, including rejection of bids after an auction closes
- Winner selection when an auction ends
 
## Screenshots
 
| Homepage | Auction list |
|---|---|
| ![Homepage](docs/screenshots/homepage.png) | ![Auction list](docs/screenshots/auction-list.png) |
 
| Auction details with bidding | User dashboard |
|---|---|
| ![Bidding](docs/screenshots/bidding.png) | ![Dashboard](docs/screenshots/dashboard.png) |
 
| Winner announcement |
|---|
| ![Winner modal](docs/screenshots/winner-modal.png) |
 
## Known Issues
 
- The hosted backend is paused because the free tier ran out.
- Auto-refresh uses 30-second polling instead of WebSockets.
- Email sending is limited on the free SMTP tier.
 
## Roadmap
 
- WebSocket support for real-time bid updates
- Image upload for auction items
- Payment gateway integration (sandbox)
- Advanced search and filtering
- User ratings and reviews
- Admin dashboard
 
## License
 
Released under the MIT License.
 
## Author
 
**Rhitav Gangopadhyay**, B.Tech CSE Graduate, KIIT University, Bhubaneswar
 
- Email: rhitav28@gmail.com
- LinkedIn: https://www.linkedin.com/in/rhitav-gangopadhyay547
- GitHub: https://github.com/ron457
 
## Acknowledgments
 
- KIIT University for the project inspiration
- The Spring Boot community for its documentation
- The Bootstrap team for the responsive UI framework
 
