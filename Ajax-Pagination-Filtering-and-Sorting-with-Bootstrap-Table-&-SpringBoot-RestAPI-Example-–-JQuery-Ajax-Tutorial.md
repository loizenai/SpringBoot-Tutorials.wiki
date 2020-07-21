All details at: [Ajax Pagination Filtering and Sorting with Bootstrap Table & SpringBoot RestAPI Example – JQuery Ajax Tutorial](https://loizenai.com/jquery-ajax-pagination-filtering-sorting-tutorial-bootstrap-table-springboot-restapis-examples/)

![SpringBoot Ajax Paging Sorting and Filtering](https://loizenai.com/wp-content/uploads/2020/07/JQuery-Ajax-Bootstrap-Pagination-Filtering-Sorting-Example-with-SpringBoot.png)

When we have a large dataset and we want to present it to the user in smaller chunks, pagination and sorting is often helpful solution. So in the tutorial, I introduce how to use JQuery Ajax and Bootstrap to build a table solution for pagination, filtering and sorting the fetching data with SpringBoot RestAPIs examples.

## Architecture Design

![Architecture Design](https://loizenai.com/wp-content/uploads/2020/07/JQuery-Ajax-Pagination-Filtering-Sorting-Tutorial-with-SpringBoot-RestAPIs-Example-Bootstrap-Table.png)

* We create a SpringBoot project to provide pagination, filtering and sorting data from MySQL/PostgreSQL via RestAPIs with the helpful from PagingAndSorting Repository of Spring JPA.
* We implement a Bootstrap Html view with Ajax scripts to fetch data from the RestAPIs with pagination, filtering and sorting functions.

## Goal

– Make a request at API: /api/customers/custom/pageable with pagination, filtering and sorting params as below:

* page: 0 – first page
* size: 5 – size of a page
* salary: 4000 – filtering by salary field
* agesorting: true – sorting by age
* desc: true – descending or ascending sorting

– Result:

![Network logs](https://loizenai.com/wp-content/uploads/2020/07/SpringBoot-RestAPIs-Pagination-Filtering-and-Sorting-request.png)

– JQuery Ajax Bootstrap Frontend Pagination with Filtering and Sorting table:

![Jquery Ajax Pagination](https://loizenai.com/wp-content/uploads/2020/07/JQuery-Ajax-Pagination-Filtering-Sorting-Tutorial-Results.png)


All details at: [Ajax Pagination Filtering and Sorting with Bootstrap Table & SpringBoot RestAPI Example – JQuery Ajax Tutorial](https://loizenai.com/jquery-ajax-pagination-filtering-sorting-tutorial-bootstrap-table-springboot-restapis-examples/)


Related posts:

1. [Build Angular Table Pagination Filtering Sorting with SpringBoot RestAPIs + Bootstrap Example – Angular 10-9-8-6 Tutorial](https://loizenai.com/build-angular-table-pagination-filtering-sorting-with-springboot-restapis-example-tutorial/)
2. [Build SpringBoot CRUD Application – FullStack: Frontend (Bootstrap and Ajax) to Backend (SpringBoot and MySQL/PostgreSQL database)](https://loizenai.com/build-springboot-crud-application-fullstack-frontend-bootstrap-and-ajax-to-backend-springboot-and-mysql-postgresql-database/)
3. [Angular Spring Boot JWT Authentication Example – Angular 6, 8, 9 + Spring Security + MySQL/PostgreSQL](https://loizenai.com/angular-spring-boot-jwt-authentication-example-angular-6-8-9-spring-security-mysql-postgresql/)