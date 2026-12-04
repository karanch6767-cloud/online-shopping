# ShopSphere — Java Web Review 2

Java 11 + Servlet 4 + JSP/JSTL + JDBC + MySQL 8; deploy on Tomcat 9.

## Implemented
- MySQL-backed product catalogue
- Keyword search, category filter and price sorting with PreparedStatement
- Session-based cart with stock cap
- Modular model/DAO/utility/servlet layers

## Setup
1. From the repository root, enter the module: `cd java-web-review2`.
2. Run `mysql -u root -p < database/shopsphere.sql`.
2. Set SHOPSPHERE_DB_URL, SHOPSPHERE_DB_USER and SHOPSPHERE_DB_PASSWORD.
3. Run `mvn clean package`; deploy target/shopsphere.war to Tomcat 9.
4. Visit http://localhost:8080/shopsphere/products.

## Scope limitation
Login, checkout, payment, order creation and admin functions are not implemented in this Review 2 prototype. The orders tables are schema groundwork only.

## Test checklist
Check catalogue load, keyword search, category filter, price sorting, add-to-cart, stock cap, invalid product ID and mobile layout. Record actual results after local execution.

## Team contributions
Confirm each member's real work before submission; do not use role labels as unverified claims.
