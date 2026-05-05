# Easy Config Router

A modern ISP router provisioning system (FlashFig-like tool) for bulk and single-click configuration of MikroTik routers through a web dashboard.

## Features

- **Router Management** - Add, edit, delete, and test MikroTik router connections
- **Config Templates** - Create and manage reusable RouterOS command templates with dynamic variables
- **One-Click Deployment** - Deploy configurations to single or multiple routers
- **Bulk Deployment** - Deploy to 100+ routers simultaneously with parallel execution
- **Deployment Logs** - Track all configuration changes with detailed logs
- **Secure Credential Storage** - AES-256-GCM encryption for router passwords

## Tech Stack

### Backend
- Node.js with NestJS framework
- PostgreSQL database
- node-routeros for MikroTik API
- TypeORM for database management

### Frontend
- Next.js 14 (App Router)
- React 18
- TailwindCSS
- Lucide React icons

## Prerequisites

- Node.js 20.x LTS
- PostgreSQL 15.x
- npm or yarn

## Quick Start

### 1. Clone and Install

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 2. Database Setup

Create a PostgreSQL database:
```sql
CREATE DATABASE easy_config_router;
```

### 3. Environment Configuration

Create `backend/.env`:
```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=your_password
DB_DATABASE=easy_config_router
PORT=3001
ENCRYPTION_KEY=generate-your-32-byte-hex-key
```

Generate encryption key:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 4. Start the Application

```bash
# Backend (terminal 1)
cd backend
npm run start:dev

# Frontend (terminal 2)
cd frontend
npm run dev
```

### 5. Access the Dashboard

Open http://localhost:3000

## Default Templates

The system includes 5 pre-built templates:

1. **PPPoE Server Setup** - Configure PPPoE server with address pool
2. **Hotspot Gateway** - Set up hotspot with user management
3. **Bridge with LAN** - Create bridge and configure LAN network
4. **PCQ Bandwidth Queue** - Set up PCQ queue for bandwidth management
5. **Basic Firewall Rules** - Essential firewall security rules

## API Endpoints

### Routers
- `GET /api/routers` - List all routers
- `POST /api/routers` - Add router
- `PATCH /api/routers/:id` - Update router
- `DELETE /api/routers/:id` - Delete router
- `POST /api/routers/:id/test` - Test connection

### Templates
- `GET /api/templates` - List templates
- `POST /api/templates` - Create template
- `POST /api/templates/render` - Preview rendered template

### Deployments
- `GET /api/deployments` - List deployments
- `POST /api/deployments` - Create deployment
- `POST /api/deployments/:id/execute` - Execute deployment
- `POST /api/deployments/bulk` - Bulk deployment

### Logs
- `GET /api/logs` - System logs with filters
- `GET /api/logs/recent` - Recent logs

## Security Features

- Encrypted router credentials (AES-256-GCM)
- Input validation on all endpoints
- No raw password exposure in API responses
- Prepared for JWT authentication

## License

MIT# Easy-Config-Router
# Easy-Config-Router
# Easy-Config-Router
# Easy-Config-Router
