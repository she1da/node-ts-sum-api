# TypeScript Sum API

A robust Node.js TypeScript API for calculating the sum of numbers with high precision. Built with Express.js and featuring comprehensive error handling, validation, and security middleware.

## 🚀 Features

- **High Precision Math**: Calculates sums with 12 decimal places of precision
- **TypeScript**: Fully typed codebase for better development experience
- **Security**: Helmet.js for security headers and CORS protection
- **Validation**: Input validation middleware for request validation
- **Logging**: Structured logging with custom logger utility
- **Error Handling**: Comprehensive error handling and graceful shutdown
- **Compression**: Response compression for better performance
- **Health Check**: Built-in health check endpoint

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

## 🛠️ Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd node-ts-sum-api
```

2. Install dependencies:
```bash
npm install
```

3. Create environment file (optional):
```bash
cp .env.example .env
```

## 🚀 Getting Started

### Development Mode

Run the application in development mode with hot reload:
```bash
npm run dev
```

### Production Mode

1. Build the TypeScript code:
```bash
npm run build
```

2. Start the production server:
```bash
npm start
```

### Clean Build

Remove the compiled JavaScript files:
```bash
npm run clean
```

## 📡 API Endpoints

### Health Check
- **GET** `/health`
- Returns server status and timestamp

### Calculate Sum
- **POST** `/api/sum`
- Calculates the sum of an array of numbers

#### Request Body
```json
{
  "numbers": [1.1, 2.2, 3.3, 4.4]
}
```

#### Response
```json
{
  "success": true,
  "data": {
    "sum": 11.0
  }
}
```

#### Error Response
```json
{
  "success": false,
  "error": "Numbers array is required"
}
```

## 🔧 Configuration

### Environment Variables

- `PORT`: Server port (default: 3000)
- `NODE_ENV`: Environment mode (development/production)
- `ALLOWED_ORIGINS`: Comma-separated list of allowed CORS origins (production only)

### Example .env file
```env
PORT=3000
NODE_ENV=development
ALLOWED_ORIGINS=https://yourdomain.com,https://anotherdomain.com
```

## 🏗️ Project Structure

```
src/
├── app.ts                 # Express app configuration
├── server.ts             # Server startup and process handling
├── controllers/
│   └── mathController.ts  # Math operations controller
├── middlewares/
│   ├── errorHandler.ts    # Error handling middleware
│   └── validation.ts      # Request validation middleware
├── routes/
│   └── api.ts            # API route definitions
├── types/
│   └── index.ts          # TypeScript type definitions
└── utils/
    └── logger.ts         # Logging utility
```

## 🧪 Testing

Test the API using curl or any HTTP client:

```bash
# Health check
curl http://localhost:3000/health

# Calculate sum
curl -X POST http://localhost:3000/api/sum \
  -H "Content-Type: application/json" \
  -d '{"numbers": [1.1, 2.2, 3.3]}'
```

## 🔒 Security Features

- **Helmet.js**: Security headers protection
- **CORS**: Configurable cross-origin resource sharing
- **Input Validation**: Comprehensive request validation
- **Error Handling**: Secure error responses without sensitive data exposure

## 📝 Validation Rules

The `/api/sum` endpoint validates:
- `numbers` field is required
- `numbers` must be an array
- Array cannot be empty
- All elements must be valid numbers

## 🚦 Error Handling

The API includes:
- 400 Bad Request for validation errors
- 404 Not Found for unknown routes
- 500 Internal Server Error for server errors
- Graceful shutdown handling for SIGTERM and SIGINT

## 📊 Logging

The application uses structured logging with:
- Request/response logging via Morgan
- Custom logger utility for application logs
- Error logging with stack traces

## 🛠️ Development

### Available Scripts

- `npm run dev`: Start development server with nodemon
- `npm run build`: Compile TypeScript to JavaScript
- `npm start`: Start production server
- `npm run clean`: Remove compiled files
- `npm test`: Run tests (placeholder)

### TypeScript Configuration

The project uses TypeScript with strict configuration. See `tsconfig.json` for details.

## 📦 Dependencies

### Production Dependencies
- `express`: Web framework
- `cors`: Cross-origin resource sharing
- `helmet`: Security middleware
- `morgan`: HTTP request logger
- `compression`: Response compression
- `dotenv`: Environment variable loader

### Development Dependencies
- `typescript`: TypeScript compiler
- `ts-node`: TypeScript execution for Node.js
- `nodemon`: Development server with auto-restart
- `@types/*`: TypeScript type definitions

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the ISC License.

## 🆘 Support

For support or questions, please open an issue in the repository.
