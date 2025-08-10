# Development Guide

## 🛠️ Local Development Setup

### Prerequisites
- Docker and Docker Compose installed
- Git for version control
- Code editor (VS Code, PHPStorm, etc.)
- Composer (for dependency management)

### Initial Setup

#### 1. Clone Repository
```bash
git clone https://github.com/Cyberworld-builders/talent-assessment.git
cd talent-assessment
```

#### 2. Environment Configuration
```bash
# Copy environment file
cp .env.example .env

# Configure environment variables
nano .env
```

#### 3. Start Development Environment
```bash
# Build and start containers
docker-compose up -d

# Install dependencies
docker-compose exec app composer install

# Generate application key
docker-compose exec app php artisan key:generate

# Run migrations and seed data
docker-compose exec app php artisan migrate --seed
```

#### 4. Access Application
```bash
# Web application
http://localhost:8000

# Traefik dashboard
http://localhost:8080
```

## 📁 Code Structure

### Laravel Application Structure
```
app/
├── Http/
│   ├── Controllers/          # Application controllers
│   ├── Middleware/           # Custom middleware
│   ├── Requests/             # Form request validation
│   └── helpers.php           # Helper functions
├── Models/                   # Eloquent models
├── Events/                   # Event classes
├── Listeners/                # Event listeners
├── Jobs/                     # Queue jobs
├── Policies/                 # Authorization policies
└── Providers/                # Service providers

resources/
├── views/                    # Blade templates
│   ├── dashboard/            # Dashboard views
│   ├── assessments/          # Assessment views
│   ├── reports/              # Report templates
│   └── auth/                 # Authentication views
├── assets/                   # Frontend assets
│   ├── js/                   # JavaScript files
│   └── less/                 # LESS stylesheets
└── lang/                     # Language files

config/                       # Configuration files
database/
├── migrations/               # Database migrations
├── seeds/                    # Database seeders
└── factories/                # Model factories

tests/                        # Test files
├── Unit/                     # Unit tests
├── Feature/                  # Feature tests
└── Browser/                  # Browser tests
```

### Key Files and Directories

#### **Controllers**
- `AssessmentsController.php` - Assessment management
- `UsersController.php` - User management
- `AssignmentsController.php` - Assignment workflows
- `ReportsController.php` - Report generation

#### **Models**
- `Assessment.php` - Assessment data model
- `User.php` - User management model
- `Assignment.php` - Assignment tracking model
- `Question.php` - Assessment questions model

#### **Views**
- `dashboard/` - Admin and user dashboards
- `assessments/` - Assessment creation and management
- `reports/` - Report templates and generation
- `auth/` - Authentication and user management

## 🔧 Development Workflow

### Code Standards

#### **PHP Coding Standards**
- Follow PSR-12 coding standards
- Use meaningful variable and function names
- Add comprehensive comments for complex logic
- Implement proper error handling

#### **Laravel Best Practices**
- Use Eloquent relationships properly
- Implement form request validation
- Use service classes for complex business logic
- Follow Laravel naming conventions

#### **Git Workflow**
```bash
# Create feature branch
git checkout -b feature/assessment-enhancement

# Make changes and commit
git add .
git commit -m "feat: enhance assessment creation workflow"

# Push to remote
git push origin feature/assessment-enhancement

# Create pull request
gh pr create --title "Assessment Enhancement" --body "Description of changes"
```

### Development Commands

#### **Laravel Artisan Commands**
```bash
# Generate new controller
docker-compose exec app php artisan make:controller AssessmentController

# Generate new model with migration
docker-compose exec app php artisan make:model Assessment -m

# Generate new middleware
docker-compose exec app php artisan make:middleware CheckRole

# Clear application cache
docker-compose exec app php artisan cache:clear

# View all routes
docker-compose exec app php artisan route:list
```

#### **Database Commands**
```bash
# Run migrations
docker-compose exec app php artisan migrate

# Rollback migrations
docker-compose exec app php artisan migrate:rollback

# Seed database
docker-compose exec app php artisan db:seed

# Create new migration
docker-compose exec app php artisan make:migration create_assessments_table
```

## 🧪 Testing

### Test Structure
```
tests/
├── Unit/                     # Unit tests
│   ├── Models/               # Model tests
│   ├── Services/             # Service class tests
│   └── Helpers/              # Helper function tests
├── Feature/                  # Feature tests
│   ├── Assessment/           # Assessment workflow tests
│   ├── User/                 # User management tests
│   ├── Assignment/           # Assignment tests
│   └── FileUpload/           # File upload tests
├── Integration/              # Integration tests
│   ├── S3/                   # S3 integration tests
│   ├── Email/                # Email integration tests
│   └── Database/             # Database integration tests
└── Browser/                  # Browser tests
    └── AssessmentWorkflow/   # End-to-end workflow tests
```

### Running Tests
```bash
# Run all tests
docker-compose exec app php artisan test

# Run specific test file
docker-compose exec app php artisan test tests/Feature/AssessmentTest.php

# Run tests with coverage
docker-compose exec app php artisan test --coverage

# Run browser tests
docker-compose exec app php artisan dusk
```

### Writing Tests

#### **Unit Test Example**
```php
<?php

namespace Tests\Unit\Models;

use Tests\TestCase;
use App\Models\Assessment;

class AssessmentTest extends TestCase
{
    public function test_assessment_can_be_created()
    {
        $assessment = Assessment::factory()->create([
            'name' => 'Test Assessment',
            'type' => 'AOEP'
        ]);

        $this->assertDatabaseHas('assessments', [
            'name' => 'Test Assessment',
            'type' => 'AOEP'
        ]);
    }
}
```

#### **Feature Test Example**
```php
<?php

namespace Tests\Feature;

use Tests\TestCase;
use App\Models\User;
use App\Models\Assessment;

class AssessmentCreationTest extends TestCase
{
    public function test_admin_can_create_assessment()
    {
        $admin = User::factory()->create(['role' => 'admin']);
        
        $response = $this->actingAs($admin)
            ->post('/assessments', [
                'name' => 'New Assessment',
                'type' => 'AOEP',
                'description' => 'Test assessment'
            ]);

        $response->assertRedirect('/assessments');
        $this->assertDatabaseHas('assessments', [
            'name' => 'New Assessment'
        ]);
    }
}
```

## 🔍 Debugging

### Laravel Debugging
```bash
# Enable debug mode
APP_DEBUG=true

# View logs
docker-compose exec app tail -f storage/logs/laravel.log

# Use Laravel Telescope (if installed)
http://localhost:8000/telescope
```

### Database Debugging
```bash
# Access MySQL directly
docker-compose exec mysql mysql -u root -p talent_assessment

# View database logs
docker-compose logs mysql
```

### Container Debugging
```bash
# View container logs
docker-compose logs app

# Access container shell
docker-compose exec app bash

# Check container status
docker-compose ps
```

## 📦 Package Management

### Composer Dependencies
```bash
# Install new package
docker-compose exec app composer require package/name

# Update dependencies
docker-compose exec app composer update

# Remove package
docker-compose exec app composer remove package/name
```

### NPM Dependencies (if using frontend build)
```bash
# Install dependencies
npm install

# Build assets
npm run dev

# Watch for changes
npm run watch
```

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '7.4'
      - name: Install dependencies
        run: composer install
      - name: Run tests
        run: php artisan test
```

## 📚 Development Resources

### Documentation
- [Laravel Documentation](https://laravel.com/docs)
- [PHP Documentation](https://www.php.net/docs.php)
- [Docker Documentation](https://docs.docker.com/)
- [AWS SDK Documentation](https://docs.aws.amazon.com/sdk-for-php/)

### Development Tools
- **Laravel Telescope**: Application debugging and monitoring
- **Laravel Debugbar**: Development debugging toolbar
- **PHPUnit**: Testing framework
- **Laravel Dusk**: Browser testing

### Code Quality Tools
- **PHP_CodeSniffer**: Code style checking
- **PHPStan**: Static analysis
- **Laravel Pint**: Code style fixer
- **PHP Mess Detector**: Code quality analysis

---

**Next:** [Infrastructure Management](Infrastructure-Management) | [Troubleshooting](Troubleshooting)
