# Family Tree Builder - Docker Images

🐳 **Public Docker images for the Family Tree Builder application**

This repository contains the pre-built Docker images for the Family Tree Builder project. The source code is maintained in the main repository at
[novizna-codes/familly-tree](https:github.com/novizna-codes/familly-tree).

## 📦 Available Images

### Backend (Laravel API)
```bash
docker pull ghcr.io/novizna-public/familly-tree/backend:latest
```

### Frontend (React App)
```bash
docker pull ghcr.io/novizna-public/familly-tree/frontend:latest
```

## 🚀 Quick Start

### Using Docker Compose

Create a `docker-compose.yml` file:

```yaml
version: '3.8'

services:
  # MySQL Database
  db:
    image: mysql:8.0
    container_name: family-tree-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: your_root_password
      MYSQL_DATABASE: family_tree
      MYSQL_USER: family_tree_user
      MYSQL_PASSWORD: your_password
    volumes:
      - mysql_data:/var/lib/mysql
    ports:
      - "3306:3306"

  # Laravel Backend
  backend:
    image: ghcr.io/novizna-public/familly-tree/backend:latest
    container_name: family-tree-backend
    restart: always
    ports:
      - "8080:80"
    environment:
      - APP_NAME=Family Tree Builder
      - APP_ENV=production
      - APP_DEBUG=false
      - APP_URL=http:localhost:8080
      - DB_CONNECTION=mysql
      - DB_HOST=db
      - DB_PORT=3306
      - DB_DATABASE=family_tree
      - DB_USERNAME=family_tree_user
      - DB_PASSWORD=your_password
      - APP_KEY=base64:your_32_character_key_here
    depends_on:
      - db

  # React Frontend
  frontend:
    image: ghcr.io/novizna-public/familly-tree/frontend:latest
    container_name: family-tree-frontend
    restart: always
    ports:
      - "3000:80"
    environment:
      - VITE_API_URL=http:localhost:8080
      - VITE_APP_NAME=Family Tree Builder

volumes:
  mysql_data:
```

### Run the Application

```bash
# Start all services
docker-compose up -d

# Generate application key (first time only)
docker-compose exec backend php artisan key:generate

# Run database migrations (first time only)
docker-compose exec backend php artisan migrate

# Optional: Seed with sample data
docker-compose exec backend php artisan db:seed
```

### Access the Application

- **Frontend**: http:localhost:3000
- **Backend API**: http:localhost:8080/api
- **Health Check**: http:localhost:8080/api/health

## ⚙️ Configuration

### Backend Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `APP_NAME` | Application name | No | Family Tree Builder |
| `APP_ENV` | Environment (local/production) | No | production |
| `APP_DEBUG` | Debug mode | No | false |
| `APP_KEY` | Laravel encryption key | **Yes** | - |
| `APP_URL` | Backend URL | No | http:localhost:8080 |
| `DB_CONNECTION` | Database type | No | mysql |
| `DB_HOST` | Database host | Yes | db |
| `DB_PORT` | Database port | No | 3306 |
| `DB_DATABASE` | Database name | Yes | family_tree |
| `DB_USERNAME` | Database user | Yes | - |
| `DB_PASSWORD` | Database password | Yes | - |

### Frontend Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `VITE_API_URL` | Backend API URL | No | http:localhost:8080 |
| `VITE_APP_NAME` | Application name | No | Family Tree Builder |

## 🔧 Advanced Usage

### Using Specific Versions

```bash
# Pull specific version
docker pull ghcr.io/novizna-public/familly-tree/backend:v1.0.0
docker pull ghcr.io/novizna-public/familly-tree/frontend:v1.0.0

# Use in docker-compose.yml
services:
  backend:
    image: ghcr.io/novizna-public/familly-tree/backend:v1.0.0
  frontend:
    image: ghcr.io/novizna-public/familly-tree/frontend:v1.0.0
```

### Production Deployment

For production deployments, consider:

1. **Use external databases** (AWS RDS, Google Cloud SQL, etc.)
2. **Set up SSL certificates** with reverse proxy (nginx, traefik)
3. **Configure proper secrets management**
4. **Set up monitoring and logging**
5. **Use specific image tags** instead of `latest`

### Custom Configuration

```bash
# Run with custom configuration
docker run -d \
  --name family-tree-backend \
  -p 8080:80 \
  -e APP_NAME="My Family Tree" \
  -e APP_URL="https:mydomain.com" \
  -e DB_HOST="your-db-host" \
  -e DB_DATABASE="your_db" \
  -e DB_USERNAME="your_user" \
  -e DB_PASSWORD="your_password" \
  -e APP_KEY="your_app_key" \
  ghcr.io/novizna-public/familly-tree/backend:latest
```

## 🌟 Features

- **User Management**: Secure registration and authentication
- **Family Tree Creation**: Create and manage multiple family trees
- **Relationship Management**: Support for various relationship types
- **Interactive Visualization**: Modern tree visualization
- **Privacy Controls**: Granular privacy settings
- **Data Export**: Multiple export formats
- **Responsive Design**: Mobile-friendly interface

## 📚 Documentation

- **Source Code**: [novizna-codes/familly-tree](https:github.com/novizna-codes/familly-tree)
- **API Documentation**: Available at `/api/documentation` endpoint
- **Development Guide**: See main repository README

## 🐛 Issues & Support

For bug reports, feature requests, or support:

1. Check existing [issues](https:github.com/novizna-codes/familly-tree/issues)
2. Create a new issue in the [main repository](https:github.com/novizna-codes/familly-tree/issues/new)

## 🏷️ Available Tags

- `latest` - Latest stable release from main branch
- `main` - Latest build from main branch
- `v*.*.*` - Semantic version tags (e.g., v1.0.0, v1.1.0)
- `main-<sha>` - Specific commit builds

## 📋 System Requirements

### Minimum Requirements
- **RAM**: 2GB
- **Storage**: 5GB free space
- **Docker**: 20.10+
- **Docker Compose**: 2.0+

### Recommended
- **RAM**: 4GB+
- **Storage**: 10GB+ free space
- **CPU**: 2+ cores

## 🔐 Security

These images are built with security best practices:
- Non-root user execution
- Minimal base images
- Regular security updates
- No embedded secrets

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](https:github.com/novizna-codes/familly-tree/blob/main/LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please see the [main repository](https:github.com/novizna-codes/familly-tree) for development setup and contribution guidelines.

---

**Built with ❤️ for families who want to preserve their heritage and stories.**
