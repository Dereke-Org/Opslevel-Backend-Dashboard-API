# ⚓ Opslevel Backend Dashboard API ⚓

Ahoy, matey! Welcome aboard the Opslevel Backend Dashboard API vessel! This here be a mighty fine API for managin' yer operations dashboard like a proper captain commandin' their ship.

## 🏴‍☠️ What Be This Treasure?

This API be the backbone fer yer operations dashboard, allowin' ye to navigate the treacherous waters of system monitoring, service management, and operational excellence. With this trusty tool at yer side, ye'll be chartin' courses through yer infrastructure like a seasoned sea dog!

## 📜 Table of Contents

- [Prerequisites](#-prerequisites-what-ye-need-aboard)
- [Installation](#-installation-riggin-the-ship)
- [Configuration](#-configuration-settin-yer-course)
- [Usage](#-usage-sailin-the-seven-seas)
- [API Endpoints](#-api-endpoints-ports-o-call)
- [Docker](#-docker-containerized-voyage)
- [Development](#-development-joinin-the-crew)
- [Testing](#-testing-provin-yer-seaworthiness)
- [Contributing](#-contributing-recruitin-new-crew)
- [License](#-license)
- [Support](#-support-sendin-signals)

## 🗺️ Prerequisites (What Ye Need Aboard)

Before settin' sail, make sure ye have these provisions in yer hold:

- **Go 1.19+** - The wind in our sails
- **Docker** (optional) - Fer containerized voyages
- **PostgreSQL 13+** or yer preferred treasure chest (database)
- **Git** - Fer navigatin' the version control seas

## ⚙️ Installation (Riggin' the Ship)

### Clonin' the Repository

First, ye'll want to pull this vessel into yer harbor:

```bash
git clone https://github.com/your-org/Opslevel-Backend-Dashboard-API.git
cd Opslevel-Backend-Dashboard-API
```

### Installin' Dependencies

Gather all yer provisions and tools:

```bash
go mod download
go mod tidy
```

### Buildin' the Binary

Forge yer executable like a blacksmith craftin' a cutlass:

```bash
go build -o opslevel-api ./cmd/api
```

## 🧭 Configuration (Settin' Yer Course)

Create a `config.yaml` file or set yer environment variables like a proper navigator:

```yaml
server:
  port: 8080
  host: 0.0.0.0

database:
  host: localhost
  port: 5432
  user: captain
  password: treasure_map
  dbname: opslevel_db

logging:
  level: info
```

Or ye can use environment variables (the old salt's way):

```bash
export SERVER_PORT=8080
export DB_HOST=localhost
export DB_PORT=5432
export DB_USER=captain
export DB_PASSWORD=treasure_map
export DB_NAME=opslevel_db
```

## 🚢 Usage (Sailin' the Seven Seas)

### Startin' the Server

Hoist the colors and set sail:

```bash
./opslevel-api
```

Or if ye be usin' Go directly:

```bash
go run ./cmd/api
```

The API will be ready fer plunderin' at `http://localhost:8080`

## 🗺️ API Endpoints (Ports o' Call)

Here be the treasure map of available routes:

### Health Check
```
GET /health
```
Check if the ship be seaworthy!

### Services
```
GET    /api/v1/services
POST   /api/v1/services
GET    /api/v1/services/{id}
PUT    /api/v1/services/{id}
DELETE /api/v1/services/{id}
```

### Teams
```
GET    /api/v1/teams
POST   /api/v1/teams
GET    /api/v1/teams/{id}
PUT    /api/v1/teams/{id}
DELETE /api/v1/teams/{id}
```

### Metrics
```
GET    /api/v1/metrics
POST   /api/v1/metrics
GET    /api/v1/metrics/{id}
```

### Dashboard
```
GET    /api/v1/dashboard
GET    /api/v1/dashboard/summary
```

## 🐳 Docker (Containerized Voyage)

Fer those who prefer a self-contained vessel:

### Buildin' the Image

```bash
docker build -t opslevel-api:latest .
```

### Runnin' the Container

```bash
docker run -d \
  --name opslevel-api \
  -p 8080:8080 \
  -e DB_HOST=your_db_host \
  -e DB_PORT=5432 \
  -e DB_USER=captain \
  -e DB_PASSWORD=treasure_map \
  -e DB_NAME=opslevel_db \
  opslevel-api:latest
```

### Docker Compose

Or ye can use this docker-compose configuration:

```yaml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      - DB_HOST=postgres
      - DB_PORT=5432
      - DB_USER=captain
      - DB_PASSWORD=treasure_map
      - DB_NAME=opslevel_db
    depends_on:
      - postgres
  
  postgres:
    image: postgres:13-alpine
    environment:
      - POSTGRES_USER=captain
      - POSTGRES_PASSWORD=treasure_map
      - POSTGRES_DB=opslevel_db
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Then hoist anchor with:

```bash
docker-compose up -d
```

## 🔧 Development (Joinin' the Crew)

### Settin' Up Yer Development Quarters

1. Install development dependencies:
```bash
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
go install github.com/swaggo/swag/cmd/swag@latest
```

2. Run the linter to keep yer code shipshape:
```bash
golangci-lint run
```

3. Generate API documentation:
```bash
swag init -g cmd/api/main.go
```

### Project Structure

Here be how we've organized our ship:

```
.
├── cmd/
│   └── api/          # Main application entry
├── internal/
│   ├── handlers/     # HTTP request handlers
│   ├── models/       # Data models
│   ├── repository/   # Database operations
│   ├── service/      # Business logic
│   └── middleware/   # HTTP middleware
├── pkg/              # Public packages
├── config/           # Configuration files
├── migrations/       # Database migrations
└── docs/             # API documentation
```

## 🧪 Testing (Provin' Yer Seaworthiness)

Before settin' sail, make sure everythin' works proper:

### Run All Tests

```bash
go test ./...
```

### Run Tests with Coverage

```bash
go test -v -cover ./...
```

### Run Integration Tests

```bash
go test -tags=integration ./...
```

## 🤝 Contributing (Recruitin' New Crew)

We be always lookin' fer able-bodied sailors to join our crew! Before ye start swabbin' decks, check out our [PIRATES.md](./PIRATES.md) fer the code of conduct and contribution guidelines, written in proper pirate fashion!

### Quick Contribution Guide:

1. **Fork the repository** - Claim yer own piece of this vessel
2. **Create a branch** - `git checkout -b feature/amazing-treasure`
3. **Make yer changes** - Write clean, tested code
4. **Commit yer work** - `git commit -m "Arr! Add amazing treasure feature"`
5. **Push to yer fork** - `git push origin feature/amazing-treasure`
6. **Open a Pull Request** - Let the crew review yer work!

Remember: All commits must follow our pirate commit message convention as detailed in [PIRATES.md](./PIRATES.md)!

## 📄 License

This project be sailin' under the MIT License - see the LICENSE file fer details. Use it freely, but give credit where credit be due, ye scurvy dog!

## 💬 Support (Sendin' Signals)

If ye be havin' trouble or need to send a signal:

- **Issues**: Report bugs or request features on our [GitHub Issues](https://github.com/your-org/Opslevel-Backend-Dashboard-API/issues)
- **Discussions**: Join the crew in [GitHub Discussions](https://github.com/your-org/Opslevel-Backend-Dashboard-API/discussions)
- **Email**: Send a message in a bottle to support@opslevel.example.com

## 🏴‍☠️ Acknowledgments

A hearty "yo ho ho!" to all the brave souls who've contributed to this project. May yer code be bug-free and yer deployments smooth sailin'!

---

**Fair winds and following seas!** ⛵

*Remember: The code is more what ye'd call "guidelines" than actual rules... but do follow 'em anyway, savvy?*
