---
type: note
related_to: "[[nestjs]]"
url: https://medium.com/@andrewgouveasouza/stop-writing-manual-api-clients-meet-nestsync-the-type-safe-bridge-for-nestjs-b954ffc8bffe
---

# NestSync — Type-Safe API Clients for NestJS

## Overview
NestSync is a tool that automatically generates type-safe API clients for NestJS applications, eliminating the need to write manual client code. It leverages your existing DTOs and controllers to create fully-typed clients.

## Key Benefits

### Type Safety
- Automatically generates clients based on your NestJS DTOs
- Full TypeScript support with autocomplete
- Eliminates type mismatches between backend and frontend

### Developer Experience
- No manual client code maintenance
- Clients stay in sync with API changes
- Reduces boilerplate code significantly

## How It Works
- Parses your NestJS controllers and DTOs
- Generates client SDK with matching types
- Provides methods that correspond to your controller endpoints
- Ensures request/response types match exactly

## Use Cases
- Frontend teams consuming NestJS backends
- Microservice communication
- Mobile app backends
- Reducing integration errors between services

## Example

### Backend Controller
```typescript
// users.controller.ts
import { Controller, Get, Post, Body } from '@nestjs/common';
import { CreateUserDto, UserDto } from './dto';

@Controller('users')
export class UsersController {
  @Get()
  findAll(): Promise<UserDto[]> {
    // ... implementation
  }

  @Post()
  create(@Body() createUserDto: CreateUserDto): Promise<UserDto> {
    // ... implementation
  }
}
```

### Generated Client Usage
```typescript
// Generated client provides full type safety
import { ApiClient } from '@nestjs-nestsync/client';

const api = new ApiClient('https://api.example.com');

// Fully typed request and response
const users = await api.users.findAll(); // UserDto[]
const newUser = await api.users.create({
  name: 'John Doe',
  email: 'john@example.com'
}); // UserDto

// TypeScript will catch type errors
const invalid = await api.users.create({
  name: 'Jane'
  // Error: Property 'email' is missing
});
```
