# JSDoc Guide: Documentation for JavaScript

## Table of Contents
1. [Introduction](#introduction)
2. [Basic Syntax](#basic-syntax)
3. [Common Tags](#common-tags)
4. [Type Definitions](#type-definitions)
5. [Advanced Features](#advanced-features)
6. [Examples from This Project](#examples-from-this-project)
7. [Best Practices](#best-practices)

---

## Introduction

JSDoc is a documentation standard for JavaScript that uses special comment syntax to describe functions, classes, parameters, return values, and more. It helps create maintainable code by providing clear documentation that can be used by IDEs, documentation generators, and other tools.

### Why Use JSDoc?

- **IDE Support**: Better autocomplete and type hints
- **Documentation Generation**: Auto-generate HTML documentation
- **Type Checking**: Some tools can use JSDoc for type checking
- **Code Understanding**: Makes code self-documenting

---

## Basic Syntax

JSDoc comments start with `/**` (note the double asterisk) and end with `*/`. They must be placed directly above the code they document.

### Basic Example

```javascript
/**
 * Adds two numbers together
 * @param {number} a - The first number
 * @param {number} b - The second number
 * @returns {number} The sum of a and b
 */
export const add = (a, b) => a + b;
```

---

## Common Tags

### @param

Describes function parameters. Format: `@param {type} name - description`

**Example from `src/common/utils.js`:**

```javascript
/**
 * Hashes a password using bcrypt
 * @param {string} password - The plain text password to hash
 * @returns {Promise<string>} A promise that resolves to the hashed password
 */
export const hashPassword = async (password) => {
    const salt = await bcrypt.genSalt(10);
    return await bcrypt.hash(password, salt);
}
```

**Multiple Parameters:**

```javascript
/**
 * Compares a plain text password with a hashed password
 * @param {string} password - The plain text password to compare
 * @param {string} hash - The hashed password to compare against
 * @returns {Promise<boolean>} A promise that resolves to true if passwords match
 */
export const comparePassword = async (password, hash) => {
    return await bcrypt.compare(password, hash);
}
```

**Optional Parameters:**

```javascript
/**
 * Retrieves all users matching the given parameters
 * @param {Object} [params={}] - Optional query parameters for filtering users
 * @returns {Promise<Array>} A promise that resolves to an array of user objects
 */
export const getAllUsers = async (params ={}) => {
    return await User.find(params).exec();
}
```

### @returns / @return

Describes what a function returns. Format: `@returns {type} description`

**Example from `src/modules/auth/auth.service.js`:**

```javascript
/**
 * Signs up a new user
 * @param {Object} payload - User registration data
 * @param {string} payload.email - User's email address
 * @param {string} payload.password - User's password
 * @param {string} [payload.name] - User's name (optional)
 * @returns {Promise<Object>} User details without password
 * @throws {ConflictError} If email is already taken
 */
export const signUp = async (payload) => {
    const user  = await userService.getUserByEmail(payload.email);
    if(user) throw new ConflictError('This email has been taken');
    const {password, ...details } = await userService.createUser(payload);
    return details;
}
```

### @throws

Documents exceptions that a function may throw. Format: `@throws {ErrorType} description`

**Example from `src/modules/auth/auth.service.js`:**

```javascript
/**
 * Authenticates a user and returns a JWT token
 * @param {Object} payload - Login credentials
 * @param {string} payload.email - User's email address
 * @param {string} payload.password - User's password
 * @returns {Promise<string>} JWT authentication token
 * @throws {NotFoundError} If user with email doesn't exist
 * @throws {AuthenticationError} If password is incorrect
 */
export const signIn = async (payload) => {
    const user = await userService.getUserByEmail(payload.email);
    if(!user) throw new NotFoundError('Invalid email or password');
    if(!(await comparePassword(payload.password, user.password))) 
        throw new AuthenticationError('Invalid email or password');
    // ... rest of function
}
```

### @description / @desc

Provides a description of the function, class, or variable. This is often the first line of the JSDoc comment.

```javascript
/**
 * Wraps an async function to automatically handle errors in Express routes
 * @description This utility prevents the need for try-catch blocks in every route handler
 * @param {Function} fn - The async function to wrap
 * @returns {Function} Express middleware function
 */
export function asyncWrapper(fn) {
    return async (req, res, next) => {
        try {
            await fn(req, res);
        } catch (err) {
            console.error(err);
            next(err);
        }
    }
}
```

### @example

Provides usage examples for the documented code.

**Example from `src/config/config.js`:**

```javascript
/**
 * Retrieves an environment variable value, throwing an error if not found
 * @param {string} key - The environment variable key
 * @returns {string} The environment variable value
 * @throws {Error} If the environment variable is not set
 * @example
 * // Get JWT secret key
 * const secret = getOrThrowEnvKey('JWT_SECRET_KEY');
 * 
 * // This will throw an error if MY_KEY doesn't exist
 * const value = getOrThrowEnvKey('MY_KEY');
 */
export const getOrThrowEnvKey = function (key) {
    const value = getEnvKey(key);
    if(!value) throw new Error(`Unknown env key: ${key}`);
    return value;
}
```

### @typedef

Defines a custom type that can be reused throughout your documentation.

**Example for Express Request/Response:**

```javascript
/**
 * @typedef {Object} ExpressRequest
 * @property {Object} body - Request body
 * @property {Object} params - URL parameters
 * @property {Object} query - Query string parameters
 * @property {Object} headers - Request headers
 * @property {Object} user - Authenticated user (set by middleware)
 */

/**
 * @typedef {Object} ExpressResponse
 * @property {Function} json - Send JSON response
 * @property {Function} status - Set response status code
 * @property {number} statusCode - Response status code
 */

/**
 * Express middleware to check JWT token
 * @param {ExpressRequest} req - Express request object
 * @param {ExpressResponse} res - Express response object
 * @param {Function} next - Express next middleware function
 * @throws {ForbiddenError} If token is missing or invalid
 */
export const checkToken = (req, res, next) => {
    // ... implementation
}
```

### @class / @constructor

Documents a class and its constructor.

**Example from `src/common/error-definition.js`:**

```javascript
/**
 * Base error class for application errors
 * @class
 * @extends Error
 */
export class BaseError extends Error {
    /**
     * Creates an instance of BaseError
     * @param {string} message - Error message
     */
    constructor(message) {
        super(message);
        this.name = 'BaseError';
        this.statusCode = 500;
    }
}

/**
 * Error thrown when authentication fails
 * @class
 * @extends BaseError
 */
export class AuthenticationError extends BaseError {
    /**
     * Creates an instance of AuthenticationError
     * @param {string} message - Error message
     */
    constructor(message) {
        super(message);
        this.name = 'AuthenticationError';
        this.statusCode = 401;
    }
}
```

### @property

Documents properties of an object or class.

**Example for User Model:**

```javascript
/**
 * User model schema
 * @typedef {Object} User
 * @property {string} _id - MongoDB document ID
 * @property {string} name - User's full name
 * @property {string} email - User's email address (unique)
 * @property {string} password - Hashed password
 * @property {'user'|'admin'|'super_admin'} role - User's role
 * @property {Date} createdAt - Account creation date
 * @property {Date} updatedAt - Last update date
 */

/**
 * Retrieves a user by their ID
 * @param {string} id - MongoDB user ID
 * @returns {Promise<User|null>} User object or null if not found
 */
export const getUserById = async (id) => {
    const user = await User.findById(id);
    if(!user) return null;
    return user;
}
```

### @async

Indicates that a function returns a Promise.

```javascript
/**
 * Creates a new user in the database
 * @async
 * @param {Object} payload - User data
 * @param {string} payload.name - User's name
 * @param {string} payload.email - User's email
 * @param {string} payload.password - Plain text password (will be hashed)
 * @param {'user'|'admin'|'super_admin'} [payload.role='user'] - User role
 * @returns {Promise<User>} The created user object
 */
export const createUser = async (payload) => {
    const newUser = await User.create({
        ...payload,
        password: await hashPassword(payload.password),
    });
    return newUser;
}
```

### @since

Indicates when a feature was added.

```javascript
/**
 * Validates application configuration
 * @since 1.0.0
 * @throws {ZodError} If configuration is invalid
 */
export const validateConfig = function () {
    try{
        envConfig.parse(process.env);
    }
    catch(err){
        // ... error handling
    }
}
```

### @deprecated

Marks code as deprecated.

```javascript
/**
 * Gets an environment variable (deprecated, use getOrThrowEnvKey instead)
 * @deprecated Use getOrThrowEnvKey for better error handling
 * @param {string} key - Environment variable key
 * @returns {string|undefined} Environment variable value or undefined
 */
export const getEnvKey = function (key) {
    return process.env[key];
}
```

---

## Type Definitions

JSDoc supports various JavaScript types:

### Basic Types

- `{string}` - String
- `{number}` - Number
- `{boolean}` - Boolean
- `{Object}` - Object
- `{Array}` or `{Array<type>}` - Array
- `{Function}` - Function
- `{Date}` - Date
- `{RegExp}` - Regular Expression
- `{null}` - Null
- `{undefined}` - Undefined
- `{void}` - No return value
- `{*}` - Any type
- `{?}` - Nullable (same as `{*|null}`)
- `{!}` - Non-nullable

### Union Types

```javascript
/**
 * @param {string|number} id - User ID (string or number)
 */
```

### Optional Parameters

```javascript
/**
 * @param {string} [name] - Optional name parameter
 * @param {string} [age=18] - Optional age with default value
 */
```

### Array Types

```javascript
/**
 * @param {Array<string>} roles - Array of role strings
 * @returns {Array<User>} Array of user objects
 */
```

### Object Types with Properties

```javascript
/**
 * @param {Object} user - User object
 * @param {string} user.name - User's name
 * @param {string} user.email - User's email
 * @param {number} [user.age] - Optional age
 */
```

### Function Types

```javascript
/**
 * @param {Function} callback - Callback function
 * @param {Function} callback.err - Error parameter
 * @param {Function} callback.data - Data parameter
 */
```

### Generic Types

```javascript
/**
 * @template T
 * @param {T} value - Generic value
 * @returns {T} The same value
 */
```

---

## Advanced Features

### Higher-Order Functions

**Example from `src/common/middlename/auth.middleware.js`:**

```javascript
/**
 * Creates middleware to check if user has required role(s)
 * @param {...string} roles - One or more allowed roles
 * @returns {Function} Express middleware function
 * @example
 * // Allow only admin and super_admin
 * router.get('/admin', checkUserRole('admin', 'super_admin'), handler);
 * 
 * // Allow only super_admin
 * router.delete('/users/:id', checkUserRole('super_admin'), handler);
 */
export const checkUserRole = (...roles) => {
    return (req, res, next) => {
        const role = req.user.role;
        if(!roles.includes(role)) throw new ForbiddenError('You are not authorized to make this request');
        next();
    }
}
```

### Complex Object Parameters

**Example from `src/modules/auth/auth.controller.js`:**

```javascript
/**
 * Handles user sign-in request
 * @param {Object} req - Express request object
 * @param {Object} req.body - Request body
 * @param {string} req.body.email - User's email
 * @param {string} req.body.password - User's password
 * @param {Object} res - Express response object
 * @returns {Promise<void>}
 */
export const signIn = asyncWrapper(async (req, res) => {
    const { email, password } = req.body;
    const token = await authService.signIn({email, password});

    sendSuccess(res, {
        access_token: token,
        type:  'Bearer'
    })
})
```

### Callback Functions

```javascript
/**
 * @param {Function} fn - Async function to execute
 * @param {Function} fn.req - Express request object
 * @param {Function} fn.res - Express response object
 * @returns {Function} Express middleware
 */
export function asyncWrapper(fn) {
    return async (req, res, next) => {
        try {
            await fn(req, res);
        } catch (err) {
            console.error(err);
            next(err);
        }
    }
}
```

### Module Documentation

```javascript
/**
 * @fileoverview Authentication service module
 * @module auth/service
 * @description Handles user authentication, registration, and token generation
 */

/**
 * @namespace authService
 */
```

---

## Examples from This Project

### Complete Example: Auth Service

Here's how `src/modules/auth/auth.service.js` would look with full JSDoc:

```javascript
/**
 * @fileoverview Authentication service for user sign-up, sign-in, and user retrieval
 * @module auth/service
 */

import * as userService from '../users/users.service.js';
import jwt from 'jsonwebtoken';
import {comparePassword} from "../../common/utils.js";
import {AuthenticationError, ConflictError, NotFoundError} from "../../common/error-definition.js";
import {getOrThrowEnvKey} from "../../config/config.js";

/**
 * Registers a new user in the system
 * @param {Object} payload - User registration data
 * @param {string} payload.email - User's email address (must be unique)
 * @param {string} payload.password - Plain text password (will be hashed)
 * @param {string} payload.name - User's full name
 * @param {'user'|'admin'|'super_admin'} [payload.role='user'] - User's role
 * @returns {Promise<Object>} User object without password field
 * @throws {ConflictError} When email is already registered
 * @example
 * const user = await signUp({
 *   email: 'user@example.com',
 *   password: 'securePassword123',
 *   name: 'John Doe'
 * });
 */
export const signUp = async (payload) => {
    const user  = await userService.getUserByEmail(payload.email);
    if(user) throw new ConflictError('This email has been taken');
    const {password, ...details } = await userService.createUser(payload);
    return details;
}

/**
 * Authenticates a user and generates a JWT token
 * @param {Object} payload - Login credentials
 * @param {string} payload.email - User's email address
 * @param {string} payload.password - User's plain text password
 * @returns {Promise<string>} JWT authentication token
 * @throws {NotFoundError} When user with email doesn't exist
 * @throws {AuthenticationError} When password is incorrect
 * @example
 * const token = await signIn({
 *   email: 'user@example.com',
 *   password: 'securePassword123'
 * });
 */
export const signIn = async (payload) => {
    const user = await userService.getUserByEmail(payload.email);
    if(!user) throw new NotFoundError('Invalid email or password');
    if(!(await comparePassword(payload.password, user.password))) 
        throw new AuthenticationError('Invalid email or password');
    delete user.password;
    const token = jwt.sign({
        ...user,
        id: user._id
    }, getOrThrowEnvKey('JWT_SECRET_KEY'), {
        expiresIn: getOrThrowEnvKey('JWT_EXPIRY')
    });
    return token;
}

/**
 * Retrieves user information by ID (password excluded)
 * @param {string} id - MongoDB user ID
 * @returns {Promise<Object|null>} User object without password, or null if not found
 * @example
 * const user = await getUser('507f1f77bcf86cd799439011');
 */
export const getUser = async (id) => {
    const user = await userService.getUserById(id);
    if(!user) return null;
    delete user.password;
    return user;
}
```

### Complete Example: Utility Functions

Here's how `src/common/utils.js` would look with full JSDoc:

```javascript
/**
 * @fileoverview Common utility functions for the application
 * @module common/utils
 */

import bcrypt from 'bcrypt';

/**
 * Wraps an async Express route handler to automatically catch and forward errors
 * @param {Function} fn - Async Express route handler function
 * @param {Function} fn.req - Express request object
 * @param {Function} fn.res - Express response object
 * @returns {Function} Express middleware that handles errors automatically
 * @example
 * // Instead of:
 * router.get('/users', async (req, res, next) => {
 *   try {
 *     const users = await getUsers();
 *     res.json(users);
 *   } catch (err) {
 *     next(err);
 *   }
 * });
 * 
 * // You can write:
 * router.get('/users', asyncWrapper(async (req, res) => {
 *   const users = await getUsers();
 *   res.json(users);
 * }));
 */
export function asyncWrapper(fn) {
    return async (req, res, next) => {
        try {
            await fn(req, res);
        } catch (err) {
            console.error(err);
            next(err);
        }
    }
}

/**
 * Hashes a password using bcrypt with salt rounds of 10
 * @async
 * @param {string} password - Plain text password to hash
 * @returns {Promise<string>} Hashed password
 * @throws {Error} If hashing fails
 * @example
 * const hashedPassword = await hashPassword('myPassword123');
 * // Returns: '$2b$10$...'
 */
export const hashPassword = async (password) => {
    const salt = await bcrypt.genSalt(10);
    return await bcrypt.hash(password, salt);
}

/**
 * Compares a plain text password with a bcrypt hash
 * @async
 * @param {string} password - Plain text password to verify
 * @param {string} hash - Bcrypt hash to compare against
 * @returns {Promise<boolean>} True if passwords match, false otherwise
 * @example
 * const isValid = await comparePassword('myPassword123', storedHash);
 * if (isValid) {
 *   // User authenticated
 * }
 */
export const comparePassword = async (password, hash) => {
    return await bcrypt.compare(password, hash);
}

/**
 * Adds two numbers together
 * @param {number} a - First number
 * @param {number} b - Second number
 * @returns {number} Sum of a and b
 * @example
 * add(5, 3); // Returns 8
 */
export const add = (a, b) => a + b;

/**
 * Subtracts the second number from the first
 * @param {number} a - Number to subtract from
 * @param {number} b - Number to subtract
 * @returns {number} Difference of a and b
 * @example
 * subtract(10, 3); // Returns 7
 */
export const subtract = (a, b) => a - b;
```

---

## Best Practices

### 1. Always Document Public APIs

Document all exported functions, classes, and constants that other modules might use.

### 2. Be Descriptive

```javascript
// ❌ Bad
/**
 * @param {string} e - email
 */

// ✅ Good
/**
 * @param {string} email - User's email address for authentication
 */
```

### 3. Document Complex Types

Use `@typedef` for complex objects that are used in multiple places.

```javascript
/**
 * @typedef {Object} UserPayload
 * @property {string} email - User's email address
 * @property {string} password - Plain text password
 * @property {string} name - User's full name
 * @property {'user'|'admin'|'super_admin'} [role='user'] - User role
 */
```

### 4. Include Examples

Examples help developers understand how to use your code.

```javascript
/**
 * @example
 * const result = await myFunction({ key: 'value' });
 * console.log(result); // { success: true }
 */
```

### 5. Document Errors

Always document what errors can be thrown.

```javascript
/**
 * @throws {ValidationError} If input is invalid
 * @throws {NotFoundError} If resource doesn't exist
 */
```

### 6. Use Consistent Formatting

Keep JSDoc comments consistent across your codebase.

### 7. Document Async Functions

Always mark async functions and document their return types as Promises.

```javascript
/**
 * @async
 * @returns {Promise<User>}
 */
```

### 8. Document Optional Parameters

Always mark optional parameters with square brackets.

```javascript
/**
 * @param {string} required - Required parameter
 * @param {string} [optional] - Optional parameter
 * @param {string} [withDefault='default'] - Optional with default
 */
```

---

## Generating Documentation

### Using JSDoc CLI

1. Install JSDoc globally:
```bash
npm install -g jsdoc
```

2. Generate documentation:
```bash
jsdoc src/ -d docs/
```

3. Configure JSDoc with `jsdoc.json`:
```json
{
  "source": {
    "include": ["./src"],
    "exclude": ["./src/**/*.test.js"]
  },
  "opts": {
    "destination": "./docs",
    "recurse": true
  },
  "plugins": ["plugins/markdown"],
  "templates": {
    "cleverLinks": true,
    "monospaceLinks": true
  }
}
```

### Using TypeScript with JSDoc

JSDoc comments can provide type information for JavaScript files, and TypeScript can use them for type checking when using `// @ts-check` at the top of files.

```javascript
// @ts-check

/**
 * @param {string} name
 * @returns {string}
 */
function greet(name) {
    return `Hello, ${name}!`;
}
```

---

## Summary

JSDoc is a powerful tool for documenting JavaScript code. Key takeaways:

- Use `/** */` for JSDoc comments
- Document parameters with `@param {type} name - description`
- Document return values with `@returns {type} description`
- Document errors with `@throws {ErrorType} description`
- Use `@example` to show usage
- Use `@typedef` for complex reusable types
- Always document public APIs
- Be descriptive and consistent

By following these practices and using the examples from this project, you can create well-documented, maintainable JavaScript code.

