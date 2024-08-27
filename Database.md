This section introduces the different tables that are part of the database. The database is SQL based.

# Database Schema

## Users Table

| Column Name        | Data Type      | Constraints                                       | Description                                 |
|--------------------|----------------|---------------------------------------------------|---------------------------------------------|
| `user_id`          | INT            | PRIMARY KEY, AUTO_INCREMENT                       | Unique identifier for each user.            |
| `name`             | VARCHAR(100)   | NOT NULL                                          | The user's name.                            |
| `password`         | VARCHAR(255)   | NOT NULL                                          | Hashed password for authentication.         |
| `current_program_id` | INT          | FOREIGN KEY (references `programs.program_id`)    | The current program the user is following.  |

## Programs Table

| Column Name    | Data Type      | Constraints                                       | Description                                |
|----------------|----------------|---------------------------------------------------|--------------------------------------------|
| `program_id`   | INT            | PRIMARY KEY, AUTO_INCREMENT                       | Unique identifier for each program.        |
| `program_name` | VARCHAR(100)   | NOT NULL                                          | The name of the program.                   |
| `days_per_week`| INT            | NOT NULL                                          | Number of days per week the program is designed for. |

## Exercises Table

| Column Name    | Data Type      | Constraints                                       | Description                                |
|----------------|----------------|---------------------------------------------------|--------------------------------------------|
| `exercise_id`  | INT            | PRIMARY KEY, AUTO_INCREMENT                       | Unique identifier for each exercise.       |
| `exercise_name`| VARCHAR(100)   | NOT NULL                                          | The name of the exercise.                  |
| `is_main`      | BOOLEAN        | NOT NULL                                          | Indicates if the exercise is a "main" exercise (TRUE) or a hypertrophy exercise (FALSE). |

## ProgramExercises Table

| Column Name         | Data Type      | Constraints                                       | Description                                |
|---------------------|----------------|---------------------------------------------------|--------------------------------------------|
| `program_exercise_id`| INT           | PRIMARY KEY, AUTO_INCREMENT                       | Unique identifier for each entry.          |
| `program_id`        | INT            | FOREIGN KEY (references `programs.program_id`)    | The program this exercise is part of.      |
| `exercise_id`       | INT            | FOREIGN KEY (references `exercises.exercise_id`)  | The exercise included in the program.      |
| `sets`              | INT            | NOT NULL                                          | Number of sets for this exercise in the program. |
| `reps`              | INT            | NOT NULL                                          | Number of reps per set for this exercise.  |
| `day_of_week`       | INT            | NOT NULL                                          | The day of the week (1-7) this exercise is performed on. |

## History Table

| Column Name     | Data Type      | Constraints                                       | Description                                |
|-----------------|----------------|---------------------------------------------------|--------------------------------------------|
| `history_id`    | INT            | PRIMARY KEY, AUTO_INCREMENT                       | Unique identifier for each history entry.  |
| `user_id`       | INT            | FOREIGN KEY (references `users.user_id`)          | The user who performed the exercise.       |
| `exercise_id`   | INT            | FOREIGN KEY (references `exercises.exercise_id`)  | The exercise that was performed.           |
| `date`          | DATE           |                                                   | The date when the exercise was performed.  |
| `sets_completed`| INT            |                                                   | Number of sets completed on this date.     |
| `reps_completed`| INT            |                                                   | Number of reps completed per set on this date. |
| `weight_used`   | FLOAT          |         



