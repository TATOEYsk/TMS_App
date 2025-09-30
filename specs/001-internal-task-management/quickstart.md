# Quickstart Guide: Internal Task Management System

**Date**: September 30, 2025  
**Feature**: Internal Task Management System  
**Phase**: 1 - Development Setup & Validation

## Prerequisites

### Development Environment
- **.NET 8 SDK**: Download from [Microsoft .NET](https://dotnet.microsoft.com/download/dotnet/8.0)
- **PostgreSQL 15+**: Database server for data persistence
- **Docker & Docker Compose**: For containerized services
- **Flutter SDK 3.x**: For mobile application development
- **Visual Studio Code**: Recommended IDE with extensions:
  - C# Dev Kit
  - Flutter & Dart extensions
  - PostgreSQL extension

### System Requirements
- **Memory**: 8GB RAM minimum, 16GB recommended
- **Storage**: 10GB free space for development tools and databases
- **Network**: Internet access for package downloads and email testing

## Backend Setup (.NET 8 API)

### 1. Project Structure Creation
```bash
cd /Users/satjapolkaewkead/Documents/sep_project

# Create solution and projects
dotnet new sln -n TMS
dotnet new webapi -n Api -o src/Api
dotnet new classlib -n Application -o src/Application
dotnet new classlib -n Domain -o src/Domain
dotnet new classlib -n Infrastructure -o src/Infrastructure
dotnet new xunit -n UnitTests -o tests/UnitTests
dotnet new xunit -n IntegrationTests -o tests/IntegrationTests

# Add projects to solution
dotnet sln add src/Api/Api.csproj
dotnet sln add src/Application/Application.csproj
dotnet sln add src/Domain/Domain.csproj
dotnet sln add src/Infrastructure/Infrastructure.csproj
dotnet sln add tests/UnitTests/UnitTests.csproj
dotnet sln add tests/IntegrationTests/IntegrationTests.csproj

# Set up project references
dotnet add src/Api/Api.csproj reference src/Application/Application.csproj
dotnet add src/Api/Api.csproj reference src/Infrastructure/Infrastructure.csproj
dotnet add src/Application/Application.csproj reference src/Domain/Domain.csproj
dotnet add src/Infrastructure/Infrastructure.csproj reference src/Application/Application.csproj
dotnet add tests/UnitTests/UnitTests.csproj reference src/Domain/Domain.csproj
dotnet add tests/IntegrationTests/IntegrationTests.csproj reference src/Api/Api.csproj
```

### 2. Package Installation
```bash
# Core packages for each project
cd src/Api
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package Microsoft.AspNetCore.ApiVersioning
dotnet add package Swashbuckle.AspNetCore
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Sinks.Console
dotnet add package Serilog.Sinks.File

cd ../Application
dotnet add package MediatR
dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection
dotnet add package FluentValidation.DependencyInjectionExtensions

cd ../Infrastructure
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Tools

cd ../../tests/IntegrationTests
dotnet add package Testcontainers.PostgreSql
dotnet add package Microsoft.AspNetCore.Mvc.Testing
```

### 3. Database Setup
```bash
# Start PostgreSQL with Docker Compose
cat > docker-compose.yml << EOF
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: tms_dev
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: devpass123
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
volumes:
  postgres_data:
EOF

docker-compose up -d postgres
```

### 4. Configuration Setup
```bash
# Update appsettings.json in src/Api
cat > src/Api/appsettings.Development.json << EOF
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=tms_dev;Username=postgres;Password=devpass123"
  },
  "Kestrel": {
    "Endpoints": {
      "Http": {
        "Url": "http://0.0.0.0:5000"
      }
    }
  },
  "Authentication": {
    "Jwt": {
      "Key": "super-secret-key-for-development-only-32-chars",
      "Issuer": "TMS-API",
      "Audience": "TMS-Users",
      "ExpireMinutes": 15,
      "RefreshExpireDays": 7
    }
  },
  "Email": {
    "SmtpHost": "localhost",
    "SmtpPort": 1025,
    "UseSsl": false,
    "FromAddress": "noreply@tms.local"
  },
  "FileStorage": {
    "MaxFileSizeMB": 50,
    "MaxFilesPerSubmission": 10,
    "AllowedExtensions": [".pdf", ".doc", ".docx", ".txt", ".jpg", ".png"],
    "StoragePath": "./uploads"
  }
}
EOF
```

### 5. Initial Migration
```bash
# Create and apply initial migration
cd src/Api
dotnet ef migrations add InitialCreate -p ../Infrastructure -s . -o Data/Migrations
dotnet ef database update -p ../Infrastructure -s .
```

### 6. Run Backend
```bash
cd src/Api
dotnet run
# API will be available at http://localhost:5000
# Swagger UI at http://localhost:5000/swagger
```

## Frontend Setup (Flutter Mobile)

### 1. Project Creation
```bash
# Create Flutter project
cd /Users/satjapolkaewkead/Documents/sep_project
flutter create mobile --org com.company.tms
cd mobile

# Add dependencies
flutter pub add get
flutter pub add dio
flutter pub add hive
flutter pub add hive_flutter
flutter pub add path_provider
flutter pub add connectivity_plus
flutter pub add permission_handler
flutter pub add file_picker
flutter pub add image_picker
flutter pub add cached_network_image

# Add dev dependencies
flutter pub add --dev build_runner
flutter pub add --dev hive_generator
flutter pub add --dev json_annotation
flutter pub add --dev json_serializable
flutter pub add --dev mockito
flutter pub add --dev integration_test
```

### 2. Project Structure Setup
```bash
# Create folder structure
mkdir -p lib/app/{bindings,routes}
mkdir -p lib/core/{constants,network,services}
mkdir -p lib/data/{datasources,models,repositories}
mkdir -p lib/domain/{entities,repositories,usecases}
mkdir -p lib/presentation/{controllers,pages,widgets}
mkdir -p test/{unit,widget,integration}
```

### 3. Configuration
```dart
// lib/core/constants/app_constants.dart
class AppConstants {
  static const String baseUrl = 'http://localhost:5000/api/v1';
  static const String appName = 'Task Management System';
  static const String version = '1.0.0';
  
  // Storage keys
  static const String tokenKey = 'access_token';
  static const String refreshTokenKey = 'refresh_token';
  static const String userKey = 'user_data';
  
  // Cache settings
  static const Duration cacheExpiry = Duration(minutes: 30);
  static const int maxCacheSize = 100;
}
```

### 4. Run Flutter App
```bash
# Run on connected device/emulator
flutter run
# For development with API connection
flutter run --dart-define=API_BASE_URL=http://localhost:5000/api/v1
```

## Validation Tests

### 1. Backend Health Check
```bash
# Test API is running
curl http://localhost:5000/health

# Expected response:
{
  "status": "Healthy",
  "version": "1.0.0",
  "timestamp": "2025-09-30T10:00:00Z",
  "checks": {
    "database": "Healthy",
    "notifications": "Healthy"
  }
}
```

### 2. Database Connection Test
```bash
# Test database connection
cd src/Api
dotnet ef database update --dry-run -p ../Infrastructure -s .
# Should show "No migrations to apply" if successful
```

### 3. Authentication Flow Test
```bash
# Test user registration (will fail until implemented)
curl -X POST http://localhost:5000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Admin",
    "email": "admin@test.com",
    "role": "Admin"
  }'

# Expected: 404 or method not implemented (until Phase 2)
```

### 4. Flutter Build Test
```bash
cd mobile
# Test Flutter build
flutter analyze
flutter test
flutter build apk --debug
# Should complete without errors
```

### 5. Integration Smoke Test
```bash
# Run basic integration test (when implemented)
cd tests/IntegrationTests
dotnet test
# Should pass basic tests (database connection, API startup)
```

## Development Workflow

### 1. Branch Strategy
```bash
# Create feature branch from main
git checkout -b feature/user-management
# Work on feature
git add .
git commit -m "feat: implement user registration"
git push origin feature/user-management
# Create PR for review
```

### 2. Testing Strategy
```bash
# Backend testing
cd tests/UnitTests && dotnet test
cd ../IntegrationTests && dotnet test

# Frontend testing
cd mobile
flutter test
flutter test integration_test/
```

### 3. Database Migrations
```bash
# Add new migration
cd src/Api
dotnet ef migrations add AddNewFeature -p ../Infrastructure -s . -o Data/Migrations

# Apply migration
dotnet ef database update -p ../Infrastructure -s .

# Rollback if needed
dotnet ef database update PreviousMigration -p ../Infrastructure -s .
```

## Troubleshooting

### Common Issues

**1. PostgreSQL Connection Failed**
```bash
# Check PostgreSQL is running
docker ps | grep postgres
# Restart if needed
docker-compose restart postgres
```

**2. .NET Migration Issues**
```bash
# Clear migration cache
dotnet ef database drop -p ../Infrastructure -s . --force
dotnet ef database update -p ../Infrastructure -s .
```

**3. Flutter Build Issues**
```bash
# Clean Flutter project
flutter clean
flutter pub get
flutter pub deps
```

**4. API CORS Issues**
```bash
# Verify CORS policy in Program.cs
# Add mobile app origin to allowed origins
```

### Performance Validation

**1. API Response Times**
```bash
# Test API performance
curl -w "@curl-format.txt" -o /dev/null -s http://localhost:5000/health
# Should be < 200ms
```

**2. Database Query Performance**
```bash
# Enable query logging in EF Core
# Check slow query log in PostgreSQL
```

**3. Mobile App Performance**
```bash
# Profile Flutter app
flutter run --profile
# Check for 60fps performance
```

## Next Steps

### Phase 2 Implementation
1. **User Management**: Registration, authentication, role management
2. **Task CRUD**: Create, read, update, delete operations  
3. **Basic Workflow**: Task assignment and status updates
4. **Database Seeding**: Test data for development

### Phase 3 Implementation  
1. **File Upload**: Attachment handling with constraints
2. **Review System**: Submission and review workflow
3. **Notifications**: Email and in-app notifications
4. **Audit Logging**: Comprehensive activity tracking

### Continuous Validation
- Run health checks after each deployment
- Validate API contracts with automated tests
- Monitor performance metrics
- Test mobile offline capabilities
- Verify security measures (authentication, authorization)

This quickstart guide provides the foundation for developing and validating the Internal Task Management System. Follow the steps in order and verify each component before proceeding to the next phase.
