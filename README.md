RoomHuntis a full-stack Java web application built using 
Servlets, JSP, JDBC, and MySQL on Apache Tomcat. It allows landlords 
to list rooms with details like title, location, price, and contact, 
while tenants can browse available rooms and book them instantly.

The system handles user registration and login via RegisterServlet 
and LoginServlet using PreparedStatement for secure DB queries. 
Room listings are managed through AddRoomServlet, and bookings are 
processed via BookRoomServlet which checks availability before 
confirming — automatically updating room status to prevent 
duplicate bookings.

Built with: Java | Servlets | JSP | JDBC | MySQL | Eclipse | Tomcat
