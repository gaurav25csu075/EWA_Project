# Food Delivery Order Processing Simulator

A simple **console-based Java 17** minor project for Enterprise Web Applications (CSL273), based on **Problem Statement 3** in the supplied guidelines (page 2).

## What it does
- Keeps a small food menu and customer list.
- Accepts `NORMAL` and `PRIORITY` orders. Priority orders are processed first; older orders come first when priorities are equal.
- Worker threads take orders from the priority queue and assign free delivery agents safely.
- Calculates prices using a Spring-injected pricing implementation.
- Saves customers, orders, order items and delivery agents in MySQL using JDBC `PreparedStatement`.
- Prints order, revenue and busiest-agent reports.

## Technologies
Java 17, Maven, Spring Core (annotation configuration + constructor injection), JDBC, MySQL, Java Collections and multithreading. No Spring Boot, frontend, Hibernate or JPA.

## Collections used
1. `HashMap<Integer, FoodItem>` — quick menu lookup by item ID.
2. `PriorityBlockingQueue<Order>` — thread-safe priority queue; priority first, then older order first.
3. `ConcurrentHashMap<Integer, DeliveryAgent>` — safe agent lookup/update across threads.
4. `ArrayList<FoodItem>` — simple list of items in one order.

## Database setup
1. Install MySQL and start the MySQL server.
2. Run `database/schema.sql` in MySQL Workbench or the MySQL command line.
3. Update `src/main/resources/db.properties` with your MySQL username and password.
4. Ensure the database name is `food_delivery`.

Default example:
- URL: `jdbc:mysql://localhost:3306/food_delivery`
- User: `root`
- Password: change this to your own MySQL password.

## Run
From the project folder:
```bash
mvn clean compile
mvn exec:java -Dexec.mainClass="com.minorproject.fooddelivery.Main"
```
If the `exec:java` goal is unavailable in your Maven setup, run `com.minorproject.fooddelivery.Main` from IntelliJ/VS Code after Maven dependencies have loaded.

## Project structure
```text
src/main/java/com/minorproject/fooddelivery/
  Main.java
  config/AppConfig.java
  model/Customer.java
  model/FoodItem.java
  model/Order.java
  model/DeliveryAgent.java
  service/PricingService.java
  service/RegularPricingService.java
  service/FestivalPricingService.java
  service/OrderService.java
  service/DeliveryAssignmentService.java
  repository/OrderRepository.java
  repository/JdbcOrderRepository.java
src/main/resources/
  db.properties
  application-context.xml
database/schema.sql
docs/design-note.md
```

## Demo scenarios
The application creates three sample customers and orders, including both NORMAL and PRIORITY orders. The processing output shows the queue order and which delivery agent received each order. At the end it prints completed/pending counts, revenue and busiest agent.

## Important viva points
- `PriorityBlockingQueue` sorts priority orders before normal orders, and FIFO within the same priority.
- `synchronized` agent assignment prevents two worker threads from taking the same agent at the same time.
- JDBC uses `PreparedStatement`; saving an order and its order items uses one transaction.
- `PricingService` has two implementations. Spring injects `RegularPricingService`; change `@Qualifier("regularPricingService")` to `@Qualifier("festivalPricingService")` in `AppConfig` to switch.
