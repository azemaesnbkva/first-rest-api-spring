# Project 2: REST API with Spring Boot

**Student:** Azema Esenbekova  
**ID:** 73299  
**University:** Vistula University  


---

### What I did in this project:
* **Built a REST API:** Created a web service using Spring Boot to manage a Product catalog.
* **Layered Structure:** Organized code into Controller, Service, Repository, and Domain layers.
* **CRUD Features:** Added functions to Create, Read, Update, and Delete products.
* **Database:** Used H2 In-memory database with Spring Data JPA to store data.
* **Custom Errors:** Used `@ControllerAdvice` to show clean 404 error messages instead of system errors.
* **Documentation:** Added Swagger UI to test the API easily in the browser.

---

### How to test:  
1.  **Run the app** in IntelliJ IDEA.
2.  **Open Swagger:** Go to http://localhost:8080/swagger-ui/index.html to test endpoints.
3.  **Check Database:** Go to http://localhost:8080/h2-console
    * **JDBC URL:** `jdbc:h2:mem:testdb`
    * **User:** `sa` (no password).

---

### My Screenshots:

![Screenshot (4).png](src/main/Screenshots/Screenshot%20%284%29.png)

**2. Creating a Product (POST Request)** Shows a successful `201 Created` status when adding a new product.  
![Screenshot(1).png](src/main/Screenshots/Screenshot%281%29.png)

**3. Custom 404 Error** Shows my custom error message when a product ID is not found.
![Screenshot (3).png](src/main/Screenshots/Screenshot%20%283%29.png)

**4. H2 Database View** Shows the data actually saved in the H2 database table.  
![Screenshot (2).png](src/main/Screenshots/Screenshot%20%282%29.png)
