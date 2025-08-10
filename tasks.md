**Refined Backlog (Tasks)**

**Epic:** Travel Itinerary Ticket Sorting API

---

**User Story 1:** As a user, I want to send a list of unordered travel tickets and receive them in the correct travel order.

**Tasks:**
1. **Project Setup**
   - Create NestJS project using CLI (`nest new itinerary-api`).
   - Configure ESLint.
   - Configure Prettier integration.
   - Install and configure Jest for unit testing.
   - Install and configure Swagger for API documentation.

2. **Database Configuration**
   - Decide on database: PostgreSQL for relational integrity.
   - Install and configure TypeORM.
   - Set up `.env` for database credentials.
   - Create `docker-compose.yml` for local PostgreSQL.

3. **Domain Models**
   - Create Ticket entity (from, to, transport details, metadata).
   - Create DTOs for request and response.
   - Implement NestJS class-validator decorators.

4. **Ticket Sorting Logic**
   - Implement algorithm to find the starting ticket (no other ticket’s destination matches its origin).
   - Chain tickets based on matching origin/destination.
   - Handle edge cases (missing tickets, disconnected paths).
   - Add unit tests for sorting algorithm.

5. **API Endpoints**
   - Input POST `/tickets/sort` endpoint.
      - Validate request payload.
      - Order the tickets and save on database or error.
      - Contract:
         - Input:
         ```
            {
               "tickets": [
                  {
                     "from": "St. Anton am Arlberg Bahnhof",
                     "to": "Innsbruck Hbf",
                     "transportType": "train",
                     "transportNumber": "RJX 765",
                     "platform": "3",
                     "seatNumber": "17C",
                     "gate": null,
                     "luggageInfo": null
                  },
                  {
                     "from": "Innsbruck Hbf",
                     "to": "Innsbruck Airport",
                     "transportType": "tram",
                     "transportNumber": "S5",
                     "platform": null,
                     "seatNumber": null,
                     "gate": null,
                     "luggageInfo": null
                  }
               ]
            }
         ```

   - Output GET `/tickets/:id`
      - Validate request payload.
      - Return ordered tickets or error.
      - Contract:
         - Output:
         ```
         {
            "itineraryId": "550e8400-e29b-41d4-a716-446655440000",
            "sortedTickets": [
               {
                  "from": "St. Anton am Arlberg Bahnhof",
                  "to": "Innsbruck Hbf",
                  "transportType": "train",
                  "transportNumber": "RJX 765",
                  "platform": "3",
                  "seatNumber": "17C",
                  "gate": null,
                  "luggageInfo": null
               },
               {
                  "from": "Innsbruck Hbf",
                  "to": "Innsbruck Airport",
                  "transportType": "tram",
                  "transportNumber": "S5",
                  "platform": null,
                  "seatNumber": null,
                  "gate": null,
                  "luggageInfo": null
               }
            ]
         }
         ```
   - Output GET `/tickets/:id/human-readable`
      - Validate request payload.
      - Return a formatted human-readable string.
      - Contract:
         - Output:
         ```
         {
            "itineraryId": "550e8400-e29b-41d4-a716-446655440000",
            "description": [
               "Start.",
               "Board train RJX 765, Platform 3 from St. Anton am Arlberg Bahnhof to Innsbruck Hbf. Seat number 17C.",
               "Board the Tram S5 from Innsbruck Hbf to Innsbruck Airport.",
               "Last destination reached."
            ]
         }
         ```
      
6. **Swagger Documentation**
   - Document all endpoints with request/response examples.
   - Add error responses to documentation.

7. **Testing**
   - Unit tests for sorting logic.
   - Mock database interactions.

8. **Deployment Setup**
   - Create Dockerfile for API.
   - Add environment variables.

---

**Acceptance Criteria:**
- API returns correctly ordered tickets.
- Handles missing or invalid tickets.
- Code follows ESLint and Prettier rules.
- Test coverage.
- Swagger documentation is complete and accessible.

