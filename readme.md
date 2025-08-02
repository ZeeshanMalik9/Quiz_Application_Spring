# Quiz Application

A Spring Boot-based Quiz Management System that allows creating and managing quizzes with random questions from a question bank.

## Project Overview

This is Phase 1 of the Quiz Application which implements core quiz functionality as a monolithic application. The system allows:

- Question management (CRUD operations)
- Dynamic quiz generation with random questions
- Quiz attempt submission and scoring

## Technology Stack

- Java 17
- Spring Boot 3.5.4
- Spring Data JPA
- MySQL Database
- Maven
- Lombok

## Database Schema

### Questions Table
```sql
CREATE TABLE questions (
    id INT PRIMARY KEY,
    question_title VARCHAR(255),
    option1 VARCHAR(255),
    option2 VARCHAR(255),
    option3 VARCHAR(255),
    option4 VARCHAR(255),
    right_answer VARCHAR(255),
    difficultylevel VARCHAR(255),
    category VARCHAR(255)
);
```

### Quiz Table
```sql
CREATE TABLE quiz (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255)
);
```

### Quiz Questions Junction Table
```sql
CREATE TABLE quiz_questions (
    quiz_id INT,
    question_id INT,
    FOREIGN KEY (quiz_id) REFERENCES quiz(id),
    FOREIGN KEY (question_id) REFERENCES questions(id)
);
```

## API Endpoints

### Question Management
- GET `/question/allQuestions` - Get all questions
- GET `/question/category/{category}` - Get questions by category
- POST `/question/addQuestion` - Add a new question

### Quiz Management
- POST `/quiz/create` - Create a new quiz
  - Parameters: 
    - category: String
    - title: String 
    - qNum: int (number of questions)
- GET `/quiz/get/{id}` - Get quiz by ID
- POST `/quiz/submit/{id}` - Submit quiz answers

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── proj/
│   │           ├── controller/
│   │           │   ├── QuestionController.java
│   │           │   └── QuizController.java
│   │           ├── DAO/
│   │           │   ├── QuestionDAO.java
│   │           │   └── QuizDAO.java
│   │           ├── models/
│   │           │   ├── Question.java
│   │           │   ├── Quiz.java
│   │           │   ├── Response.java
│   │           │   └── WrapperQuestions.java
│   │           ├── service/
│   │           │   ├── QuestionService.java
│   │           │   └── QuizService.java
│   │           └── QuizAppApplication.java
│   └── resources/
│       └── application.properties
```

## Running the Application

1. Clone the repository
2. Configure MySQL database settings in `application.properties`
3. Run using Maven:
```bash
mvn spring-boot:run
```

## Future Enhancements (Phase 2)

The next phase will focus on:
- Converting the monolithic architecture to microservices
- Implementing service discovery
- Adding API gateway
- Implementing distributed data management
- Adding authentication and authorization
- Implementing containerization with Docker

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.