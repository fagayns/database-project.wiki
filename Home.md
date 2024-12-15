Feedback System Database Project Documentation

Overview

The Feedback System project is designed to allow users to submit, manage, and review feedbacks in a structured and secure environment. It demonstrates effective use of Object-Oriented Programming (OOP) principles and integrates with a relational database for persistent storage. The project is implemented using Java and MySQL, adhering to the Model-View-Controller (MVC) design pattern.

Database Schema

The database consists of three main tables: users, feedback, and optionally, roles. These tables are normalized and interconnected to manage user roles, feedback content, and relational constraints effectively.

1. users Table

Stores user information, including their roles (Admin or Client).
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role ENUM('Admin', 'Client') NOT NULL
);

Columns:

id: Unique identifier for each user.

username: User's login name.

password: Hashed password for security.

role: User role, either Admin or Client.

2. feedback Table

Stores feedback submitted by users.
CREATE TABLE feedback (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    content TEXT NOT NULL,
    rating INT CHECK (rating BETWEEN 1 AND 5),
    date DATE NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
Columns:

id: Unique identifier for each feedback entry.

user_id: Foreign key referencing the users table.

content: Text content of the feedback.

rating: Feedback rating (1-5).

date: Date the feedback was submitted.

3. roles Table (Optional)

Manages user roles for greater flexibility.
CREATE TABLE roles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);
Columns:

id: Unique identifier for each role.

name: Role name (e.g., Admin, Client).

Relationship: Add a foreign key (role_id) in the users table to reference the roles table for more advanced role management.

Java DAO Classes

Data Access Object (DAO) Design

DAO classes encapsulate database operations such as Create, Read, Update, and Delete (CRUD). This design abstracts database interactions from business logic, ensuring modularity and maintainability.

1. UserDAO.java

Manages user-related database operations.
public class UserDAO {
    private Connection connection;

    public UserDAO() {
        connection = DatabaseConnection.getConnection();
    }

    public void createUser(User user) {
        String query = "INSERT INTO users (username, password, role) VALUES (?, ?, ?)";
        try (PreparedStatement stmt = connection.prepareStatement(query)) {
            stmt.setString(1, user.getUsername());
            stmt.setString(2, user.getPassword());
            stmt.setString(3, user.getRole());
            stmt.executeUpdate();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    public User getUserById(int userId) {
        String query = "SELECT * FROM users WHERE id = ?";
        try (PreparedStatement stmt = connection.prepareStatement(query)) {
            stmt.setInt(1, userId);
            ResultSet rs = stmt.executeQuery();
            if (rs.next()) {
                return new User(rs.getInt("id"), rs.getString("username"), rs.getString("password"), rs.getString("role"));
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return null;
    }
}
2. FeedbackDAO.java

Manages feedback-related database operations.
public class FeedbackDAO {
    private Connection connection;

    public FeedbackDAO() {
        connection = DatabaseConnection.getConnection();
    }

    public void createFeedback(Feedback feedback) {
        String query = "INSERT INTO feedback (user_id, content, rating, date) VALUES (?, ?, ?, ?)";
        try (PreparedStatement stmt = connection.prepareStatement(query)) {
            stmt.setInt(1, feedback.getUserId());
            stmt.setString(2, feedback.getContent());
            stmt.setInt(3, feedback.getRating());
            stmt.setDate(4, Date.valueOf(feedback.getDate()));
            stmt.executeUpdate();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    public List<Feedback> getAllFeedback() {
        List<Feedback> feedbacks = new ArrayList<>();
        String query = "SELECT * FROM feedback";
        try (Statement stmt = connection.createStatement(); ResultSet rs = stmt.executeQuery(query)) {
            while (rs.next()) {
                Feedback feedback = new Feedback(
                    rs.getInt("id"),
                    rs.getInt("user_id"),
                    rs.getString("content"),
                     rs.getInt("rating"),
                    rs.getDate("date").toLocalDate()
                );
                feedbacks.add(feedback);
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return feedbacks;
    }

    public void deleteFeedback(int feedbackId) {
        String query = "DELETE FROM feedback WHERE id = ?";
        try (PreparedStatement stmt = connection.prepareStatement(query)) {
            stmt.setInt(1, feedbackId);
            stmt.executeUpdate();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}

3. DatabaseConnection.java

Handles the database connection.
public class DatabaseConnection {
    private static final String URL = "jdbc:mysql://localhost:3306/feedback_system";
    private static final String USER = "root";
    private static final String PASSWORD = "";

    public static Connection getConnection() {
        try {
            return DriverManager.getConnection(URL, USER, PASSWORD);
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return null;
    }
}

Application Features

User Roles:

Admins can delete feedback.

Clients can submit feedback.

CRUD Operations:

Create, Read, and Delete feedback entries.

Graphical User Interface (GUI):

User-friendly interface created using JavaFX.

Exception Handling:

Alerts and error messages for invalid inputs or failed operations.

Testing

Unit Testing:

Unit tests are written for DAO methods to validate CRUD operations.

Examples:

createUser() test ensures a new user is added to the database.

getAllFeedback() test retrieves all feedback entries correctly.

Manual Testing:

Admin functionality (deleting feedback).

Client functionality (submitting and viewing feedback).

Validation for invalid inputs.

Conclusion

This project demonstrates the integration of Java OOP principles, a relational database, and GUI design using the MVC pattern. It provides a robust framework for managing feedback data, ensuring modularity, scalability, and ease of maintenance.



