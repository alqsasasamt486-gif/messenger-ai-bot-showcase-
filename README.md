# Messenger AI Bot
### Multi-Tenant AI Customer Service Platform

An AI-powered customer service platform that automates customer interactions through Facebook Messenger.

Designed to serve multiple businesses through shared infrastructure while maintaining independent business data and configurations.

## Project Demo

[Watch Messenger AI Bot Demo](https://youtu.be/dpXm0UJcxOk)
## Key Features

### 1. Multi-Tenant Architecture
- Multiple businesses on shared infrastructure.
- Independent Meta applications and Facebook Pages.
- Tenant-level data isolation using tenant_id.
- Tenant-specific webhook verification.

### 2. Secure AI Operations
- Controlled AI tool execution.
- Server-side pricing and inventory management.
- AI cannot directly modify prices or inventory.
- Protection against unauthorized business operations.

### 3. Order Management
- Two-step order confirmation.
- Server-generated order summaries.
- Transactional inventory updates.
- Protection against concurrent stock purchases.

### 4. Human Handoff
- Business owners can take over conversations.
- Bot automatically pauses during human intervention.
- Automatic bot resumption.

### 5. Business Dashboard
- Passwordless authentication using one-time codes.
- Product and inventory management.
- Excel bulk imports.
- Conversation monitoring and manual replies.
- Tenant isolation and CSRF protection.

### 6. Restaurant & Café Features
- Product sizes and add-ons.
- Business operating hours.
- Delivery zones and pricing.
- Store pickup.
- Menu images and promotions.

### 7. Reliability & Operations
- Persistent message processing.
- Duplicate webhook event handling.
- Recovery after application restarts.
- Health and readiness monitoring.
- Encrypted backup and recovery utilities.
- Per-tenant AI usage limits.

## Load Testing

The platform underwent controlled load testing:

- 150 simulated customer interactions.
- 150/150 successful responses.
- P95 waiting time: 65 seconds.
- Single-worker deployment configuration.
- No application errors recorded during the test.

Results reflect the tested environment and workload.

## Technology Stack

- Python
- FastAPI
- Pydantic
- PostgreSQL
- OpenAI API
- Microsoft Azure
- Linux
- Meta Messenger Platform

## Architecture

The platform uses a centralized multi-tenant architecture.

Business-critical operations, including pricing, inventory, and order execution, are controlled by backend services rather than the AI model.

## Project Status

Developed and tested with a real Facebook Page integration.

## Source Code

The source code is maintained in a private repository.

This repository is a public project showcase only.
