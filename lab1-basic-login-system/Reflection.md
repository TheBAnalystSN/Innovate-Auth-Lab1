# Reflection

This lab focused on building the foundation of an authentication system using Express and MongoDB. The most important takeaway from this assignment was understanding how password hashing and authentication work together to secure user data.

One challenge I encountered was structuring the project in a clean and scalable way. Separating concerns by using models, routes, and configuration files made the application easier to understand and debug.

Implementing password hashing with bcrypt reinforced the importance of never storing plain text passwords. Using a pre-save hook ensured that passwords are always hashed before being saved to the database.

Creating JSON Web Tokens helped solidify how authentication works after login and how tokens can be used to protect future routes.

Overall, this lab helped me better understand backend authentication fundamentals and prepared me for more advanced authorization and security concepts.
