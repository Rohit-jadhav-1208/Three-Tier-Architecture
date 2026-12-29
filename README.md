# AWS Three-Tier Architecture – Student Application Deployment

## Project Overview

This project demonstrates the deployment of a Java-based Student Registration Application using AWS Three-Tier Architecture.

The project separates the application into three layers: a presentation tier, an application tier, and a database tier. This architecture improves security, scalability, and maintainability.

The Student WAR application was provided by the course instructor. My work focused on AWS infrastructure setup, server configuration, application deployment, and database connectivity.

## Architecture Diagram

```text
                    Internet
                        |
                Internet Gateway
                        |
                 Public Subnet
                        |
                 Proxy Server (EC2)
                      Nginx
                        |
                Private Subnet 1
                        |
                Application Server
                       (EC2)
                  Java + Tomcat
                        |
                Private Subnet 2
                        |
                   Amazon RDS
                     MariaDB
```

## Three-Tier Architecture

### 1. Presentation Tier

- Hosted on an EC2 instance in a public subnet.
- Nginx acts as a reverse proxy.
- Receives incoming HTTP requests.
- Forwards requests to the application server.

### 2. Application Tier

- Hosted on an EC2 instance in a private subnet.
- Java and Apache Tomcat are installed.
- Deploys the instructor-provided `student.war` application.
- Processes student registration requests.
- Communicates with the MariaDB database.

### 3. Database Tier

- Amazon RDS for MariaDB.
- Stores student registration records.
- Database access is restricted to the application server.

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Elastic IP
- Route Tables
- Security Groups
- Amazon EC2
- Amazon RDS (MariaDB)

## Technologies Used

- Linux
- Nginx
- Java
- Apache Tomcat
- MariaDB
- Git
- GitHub

## Project Implementation

### Step 1: VPC Configuration

- Created a custom VPC.
- Created public and private subnets.
- Configured an Internet Gateway.
- Configured a NAT Gateway with Elastic IP.
- Created and associated route tables.
- Configured security groups.

### Step 2: Proxy Server Configuration

- Launched an EC2 instance in the public subnet.
- Installed and configured Nginx.
- Configured Nginx as a reverse proxy.
- Forwarded incoming HTTP requests to the private application server.

### Step 3: Application Server Configuration

- Launched an EC2 instance in a private subnet.
- Installed Java and Apache Tomcat.
- Deployed the instructor-provided `student.war` file.
- Configured database connectivity.

### Step 4: Database Configuration

- Created an Amazon RDS MariaDB database.
- Created a database named `studentapp`.
- Created the `students` table.
- Configured the application to communicate with the database.

### Step 5: Application Testing

- Opened the application using the proxy server's public IP.
- Registered a student using the registration form.
- Verified the registered student in the Students List.
- Checked the stored record using MariaDB commands.

## Database Configuration

**Database Name:** `studentapp`

**Table Name:** `students`

| Column Name | Data Type |
|---|---|
| student_id | INT |
| student_name | VARCHAR(100) |
| student_addr | VARCHAR(100) |
| student_age | VARCHAR(3) |
| student_qual | VARCHAR(20) |
| student_percent | VARCHAR(10) |
| student_year_passed | VARCHAR(10) |

## Database Verification Commands

```sql
USE studentapp;

SHOW TABLES;

DESC students;

SELECT * FROM students;
```

## Project Screenshots

### 1. Student Registration Form – Input

The registration form allows users to enter student details such as name, address, age, qualification, percentage, and year passed.

<img width="960" height="540" alt="Screenshot 2026-12-29 151954" src="https://github.com/user-attachments/assets/9567d8c7-16b7-4b50-87bb-19701fd363f8" />


### 2. Students List – Output

The Students List page displays the registered student information retrieved from the MariaDB database.

<img width="955" height="540" alt="Screenshot 2026-12-29 151921" src="https://github.com/user-attachments/assets/6e2d8e70-4e45-4b82-8122-74c1fb19431b" />


### 3. MariaDB Database Output

The following screenshot shows the database table structure and confirms that the registered student record was successfully stored in MariaDB.

<img width="960" height="539" alt="Screenshot 2026-12-29 152957" src="https://github.com/user-attachments/assets/a96fda38-a189-4495-8f1c-46da9af70c74" />


## Application Features

- Student registration
- View registered students
- Edit student records
- Delete student records
- Database connectivity
- Data storage and retrieval

## Learning Outcomes

- AWS VPC and networking configuration.
- Public and private subnet configuration.
- Internet Gateway and NAT Gateway configuration.
- EC2 instance deployment and management.
- Nginx reverse proxy configuration.
- Java application deployment using Apache Tomcat.
- Amazon RDS MariaDB connectivity.
- Database verification using SQL commands.
- Practical implementation of Three-Tier Architecture.

## Acknowledgement

Thanks to Fortune Cloud Technologies and the course instructor for their guidance and for providing the Student WAR application used in this project.

## Author

**Rohit Jadhav**

BCA Graduate | AWS & Cloud Computing Learner | Aspiring Cloud Engineer
