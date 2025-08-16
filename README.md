# Midas Core (Forage Virtual Experience)

This repository documents my work on the **JPMorgan Chase Software Engineering Virtual Experience (Forage)**.  
I worked on two major parts: **Kafka transaction streaming** and **REST API development**.

---

## 📌 Part 1: Kafka Transactions

### Tasks
1. **Kafka Setup**
   - Configured `KafkaConsumerConfig.java` for message deserialization.  
   - Created `TransactionListener.java` to listen to consumed messages.  

2. **Transaction Processing**
   - Defined a `Transaction` model class with attributes like ID, account, amount, timestamp.  
   - Ensured each incoming message was properly deserialized and validated.  

3. **Testing**
   - Implemented unit tests to verify message consumption.  
   - Debugged test failures (e.g., mismatched totals: 445 vs 627) until successful pass.  

### Key Takeaways
- Understood **how financial institutions use Kafka** for high-throughput transaction streaming.  
- Learned to build and test a **resilient listener-consumer pattern**.  
- Debugging Kafka message offsets and serialization taught real-world troubleshooting skills.  

---

## 📌 Part 2: REST API Development

### Tasks
1. **Endpoint Creation**
   - Implemented REST endpoints (`/transactions`, `/transactions/{id}`) to expose financial data.  
   - Used **Spring Boot controllers** with JSON serialization.  

2. **Integration with Kafka Data**
   - Fetched transaction data processed earlier and exposed via APIs.  
   - Handled validation and error responses.  

3. **Testing**
   - Wrote JUnit tests to ensure API correctness.  
   - Verified proper JSON responses, correct HTTP status codes, and request handling.  

### Key Takeaways
- Understood how REST APIs are structured in **enterprise-grade applications**.  
- Practiced **test-driven development (TDD)** with API tests.  
- Learned how APIs and Kafka consumers work together in financial platforms.  

---

## 🛠️ Tech Stack
- **Language:** Java 17  
- **Framework:** Spring Boot  
- **Message Broker:** Apache Kafka  
- **Testing:** JUnit 5  

---

## 🎯 Conclusion
This project gave me hands-on experience in:
- Handling **real-time financial transactions** with Kafka.  
- Designing and testing **REST APIs** for data access.  
- Debugging production-like issues in a controlled environment.  

It strengthened my confidence in **backend development** and **financial systems engineering**.
