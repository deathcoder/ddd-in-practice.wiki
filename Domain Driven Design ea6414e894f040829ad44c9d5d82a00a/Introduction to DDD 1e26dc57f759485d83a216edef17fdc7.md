# Introduction to DDD

# Summary

- DDD area of application
- Core Software Design Principles
    - YAGNI
    - KISS
- Main DDD concepts
    - Ubiquitous Language
    - Bounded Context
    - Core Domain
- Onion Architecture
- Model Isolation
- Unit Testing
- Integration Testing

# When to use DDD

✅ **The** most important **challenge is** handling **Business Logic Complexity**

❌ **The** most important **challenge is** handling big **Amount of Data**

❌ **The** most important **challenge is** about **Performance**

❌ **The** most important **challenge is** handling **Technical Complexity**

# The Onion Architecture

![Screenshot 2022-05-05 at 11.32.55.png](Introduction%20to%20DDD%201e26dc57f759485d83a216edef17fdc7/Screenshot_2022-05-05_at_11.32.55.png)

# Principles

## Isolation

![Screenshot 2022-05-05 at 11.34.31.png](Introduction%20to%20DDD%201e26dc57f759485d83a216edef17fdc7/Screenshot_2022-05-05_at_11.34.31.png)

## Clean Domain Model

A clean and isolated domain model should not depend on infrastructure such as databases etc..

### Dealing with orm side effects

## Separation of Concerns

## Test

### Coverage

Keep in mind that **100% test coverage is not always worth it**, ideally you only want ~100% unit test coverage for the inner layer that contains most of the business logic

![Screenshot 2022-05-05 at 12.24.00.png](Introduction%20to%20DDD%201e26dc57f759485d83a216edef17fdc7/Screenshot_2022-05-05_at_12.24.00.png)

### Integration Tests

[Integration testing or how to sleep well at nights](https://enterprisecraftsmanship.com/posts/integration-testing-or-how-to-sleep-well-at-nights/)

> Automated Tests that cover several pieces of the application at once
> 

Outer layers such as **Repositories, Factories and Application Services** benefits more from Integration Tests

### Unit Tests

[TDD best practices](https://enterprisecraftsmanship.com/posts/tdd-best-practices/)

**TLDR: Use test-first (TDD) approach if you know exactly what you want your code to do. Use code-first approach otherwise.**

# Entities vs Value Objects

## Equality

![Screenshot 2022-05-06 at 02.08.00.png](Introduction%20to%20DDD%201e26dc57f759485d83a216edef17fdc7/Screenshot_2022-05-06_at_02.08.00.png)

## Mutability

- **Entities are Mutable**
- **Value Objects are Immutable**

## Lifespan

**Value Objects** cannot live on their own, they should always belong to one or several entities

## Persistence

- **Entities have their own table**
- **Value Objects do NOT have their own tables**

## Relationship

- Entities
    - ✅ `Is-a` relationship (inheritance)
    - ❌ `Can-do` relationship (interface)
- Value Objects
    - In Java can be implemented using `records`