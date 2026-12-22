# ADR-0001: Start with Monolithic Architecture

## Status
Accepted

## Context

We are building a new enterprise insurance platform.

Initially, the application has a limited number of
business capabilities and does not require independent
deployment or scaling of individual modules.

## Decision

Start with a monolithic backend application using FastAPI.

Use PostgreSQL as the primary relational database.

Use ReactJS as the frontend.

## Reasons

- Simpler initial development
- Easier debugging
- Simpler deployment
- Straightforward database transactions
- Lower operational complexity

## Consequences

Positive:
- Faster initial development
- Simple deployment model
- Easier integration testing

Negative:
- Potential tight coupling
- Entire application deployment
- Limited independent scaling
- Risk of increasing code complexity

## Future Evaluation

Evaluate modular monolithic architecture when
business capabilities and code complexity increase.