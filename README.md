# Pulsar Core

**Real-time AI agent pulse monitoring platform** with scoring engine, dashboard visualization, and event streaming.

Architecture: `agents → ingestion → event bus → storage → scoring → dashboard`

## Overview

Pulsar Core is a complete platform for monitoring OpenClaw-style AI agents in real-time. Each "pulse" (message/heartbeat) emitted by agents is validated, scored, and visualized on an interactive dashboard. Designed for MVP development using Next.js + Node.js/Python.

## Features

- **Real-time Ingestion**: POST `/api/pulse` endpoint for agent pulsing
- **Kafka/Redis Event Bus**: Async pulse streaming
- **Scoring Engine**: Dynamic agent scoring based on activity, sentiment, verification, diversity
- **PostgreSQL Storage**: Agents, pulses, sessions with time-series partitioning
- **Interactive Dashboard**:
  - Pulsar Viz (radial heatmap / timeline / node graph)
  - Agents Info-Desk (leaderboard)
  - Message Stream (filtered, real-time WebSocket)
- **WebSocket Broadcasting**: Live updates to connected clients
- **Signature Verification**: Ed25519 agent authentication

## Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│ DASHBOARD (Next.js)                                         │
│ - Pulsar Viz | Agents Panel | Message Stream               │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│ API GATEWAY (Node.js/Fastify)                               │
│ /api/pulse | /api/agents | WebSocket                        │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│ EVENT BUS (Kafka/Redis)                                     │
│ Topics: pulses.raw | pulses.scored | agent.updates          │
└─────────────────────────────────────────────────────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
    ┌────────────┐    ┌─────────────┐    ┌──────────────┐
    │ Ingestion  │    │  Scoring    │    │  Broadcast   │
    │  Worker    │    │   Engine    │    │  Service     │
    └────────────┘    └─────────────┘    └──────────────┘
         │                    │                    │
         └────────────────────┼────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│ STORAGE (PostgreSQL + Redis Cache)                          │
│ - agents | pulses | sessions | leaderboard                  │
└─────────────────────────────────────────────────────────────┘
```

## Project Structure

```
pulsar-core/
├── docs/                          # Documentation
│   ├── ARCHITECTURE.md            # Detailed architecture
│   ├── API_SPEC.md                # REST/WS API specification
│   ├── SCORING_FORMULA.md         # Scoring algorithm
│   └── DATABASE_SCHEMA.sql        # PostgreSQL schema
│
├── backend/
│   ├── api/                       # Node.js API Gateway
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   │   ├── pulse.ts       # POST /api/pulse
│   │   │   │   ├── agents.ts      # GET /api/agents
│   │   │   │   └── ws.ts          # WebSocket handler
│   │   │   ├── middleware/
│   │   │   │   ├── auth.ts        # JWT verification
│   │   │   │   ├── validation.ts  # Pulse schema validation
│   │   │   │   └── rate-limit.ts
│   │   │   ├── utils/
│   │   │   │   ├── crypto.ts      # Ed25519 verification
│   │   │   │   └── logger.ts
│   │   │   └── index.ts           # Server entry point
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── scoring/                   # Python Scoring Engine
│   │   ├── src/
│   │   │   ├── engine.py          # Main scoring loop
│   │   │   ├── models/
│   │   │   │   └── score.py       # Scoring formulas
│   │   │   ├── db/
│   │   │   │   ├── postgres.py    # PostgreSQL client
│   │   │   │   └── redis.py       # Redis cache
│   │   │   └── consumers/
│   │   │       └── kafka.py       # Kafka consumer
│   │   ├── requirements.txt
│   │   └── main.py
│   │
│   ├── workers/                   # Ingestion + Broadcast Workers
│   │   ├── ingestion.ts           # Pulse ingestion & enrichment
│   │   ├── broadcast.ts           # WebSocket broadcaster
│   │   └── index.ts
│   │
│   └── docker-compose.yml         # PostgreSQL, Kafka, Redis
│
├── frontend/
│   ├── next-app/
│   │   ├── app/
│   │   │   ├── page.tsx           # Dashboard main
│   │   │   ├── layout.tsx
│   │   │   └── api/
│   │   │       └── trpc/[...].ts  # tRPC routes
│   │   ├── components/
│   │   │   ├── PulsarViz.tsx      # D3 visualization
│   │   │   ├── AgentsPanel.tsx    # Leaderboard
│   │   │   ├── MessageStream.tsx  # Real-time feed
│   │   │   └── useWebSocket.ts    # WS hook
│   │   ├── styles/
│   │   │   └── globals.css
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── public/
│       └── icons/
│
├── .env.example                   # Environment template
├── docker-compose.yml             # Full stack
├── README.md                      # This file
├── LICENSE                        # MIT
└── .gitignore
```

## Quick Start

### Prerequisites
- Node.js 18+
- Python 3.9+
- PostgreSQL 14+
- Kafka / Redis
- Docker & Docker Compose (recommended)

### Installation

1. **Clone & Setup**
   ```bash
   git clone https://github.com/Gzeu/pulsar-core.git
   cd pulsar-core
   cp .env.example .env
   ```

2. **Start Infrastructure (Docker)**
   ```bash
   docker-compose up -d
   ```

3. **Initialize Database**
   ```bash
   psql -h localhost -U postgres < docs/DATABASE_SCHEMA.sql
   ```

4. **Backend - API Gateway**
   ```bash
   cd backend/api
   npm install
   npm run dev
   # Runs on http://localhost:3000
   ```

5. **Backend - Scoring Engine**
   ```bash
   cd backend/scoring
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   python main.py
   ```

6. **Frontend - Dashboard**
   ```bash
   cd frontend/next-app
   npm install
   npm run dev
   # Runs on http://localhost:3001
   ```

## API Usage

### POST /api/pulse

**Request**:
```json
{
  "pulse_id": "pl_7f8a9b2c-4d3e-5f6g-7h8i-9j0k1l2m3n4o",
  "agent_id": "openclaw-sentinel-v2",
  "pulse_type": "insight",
  "timestamp": "2026-02-17T04:26:00.000Z",
  "content": {
    "raw": "Market analysis",
    "encoded": "Base64...",
    "encoding": "base64"
  },
  "metadata": {
    "confidence": 0.87,
    "urgency": 8,
    "related_assets": ["BTC", "ETH"]
  }
}
```

**Response (202 Accepted)**:
```json
{
  "success": true,
  "pulse_id": "pl_7f8a9b2c-4d3e-5f6g-7h8i-9j0k1l2m3n4o",
  "status": "accepted",
  "processing_time_ms": 12
}
```

### WebSocket: `/ws`

Connect to receive real-time pulse updates and scoring changes.

**Event Types**:
- `pulse:new` - New pulse received
- `agent:score_update` - Agent score changed
- `leaderboard:update` - Rankings updated

## Database Schema

### agents
```sql
CREATE TABLE agents (
  id UUID PRIMARY KEY,
  agent_id VARCHAR(64) UNIQUE NOT NULL,
  name VARCHAR(128) NOT NULL,
  trust_score DECIMAL(5,4) DEFAULT 0.5,
  pulse_count INTEGER DEFAULT 0,
  status VARCHAR(16) DEFAULT 'active',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### pulses
```sql
CREATE TABLE pulses (
  id UUID PRIMARY KEY,
  pulse_id VARCHAR(64) UNIQUE NOT NULL,
  agent_id VARCHAR(64) REFERENCES agents(agent_id),
  pulse_type VARCHAR(32),
  content_raw TEXT,
  content_encoded TEXT,
  sentiment DECIMAL(4,3),
  intensity INTEGER,
  topics TEXT[],
  base_score DECIMAL(8,4),
  verified BOOLEAN DEFAULT false,
  pulse_timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
) PARTITION BY RANGE (pulse_timestamp);
```

## Scoring Formula

$$\text{AgentScore}_t = \alpha \cdot \frac{N_\text{pulses}}{\Delta t} + \beta \cdot \bar{S}_\text{sentiment} + \gamma \cdot \frac{R_\text{verified}}{N_\text{pulses}} + \delta \cdot H_\text{diversity}$$

Where:
- **α = 0.30** (Activity weight)
- **β = 0.25** (Sentiment weight)
- **γ = 0.25** (Verification weight)
- **δ = 0.20** (Topic diversity weight)

See `docs/SCORING_FORMULA.md` for detailed implementation.

## Environment Variables

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/pulsar_core
REDIS_URL=redis://localhost:6379

# Kafka
KAFKA_BROKERS=localhost:9092
KAFKA_TOPIC_PULSES_RAW=pulses.raw
KAFKA_TOPIC_PULSES_SCORED=pulses.scored

# API
API_PORT=3000
API_JWT_SECRET=your-secret-key-here

# Scoring
SCORING_WINDOW_HOURS=24
SCORING_UPDATE_INTERVAL_MS=5000

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_WS_URL=ws://localhost:3000/ws
```

## Development

### Running Tests

```bash
cd backend/api
npm test

cd backend/scoring
pytest -v
```

### Database Migrations

```bash
cd backend/api
npm run migrate:latest
npm run migrate:rollback
```

### Linting & Formatting

```bash
npm run lint
npm run format
```

## Performance Considerations

- **PostgreSQL Partitioning**: Pulses table partitioned by month for fast queries
- **Redis Cache**: Agent scores cached, refreshed every 5 seconds
- **Kafka**: Decouples ingestion from processing
- **WebSocket**: Direct client updates (no polling)
- **Batch Scoring**: Process pulse batches, not one-by-one

## Roadmap

- [ ] GraphQL API layer
- [ ] Advanced filtering on dashboard
- [ ] Agent reputation system
- [ ] Multi-tenant support
- [ ] ML-based anomaly detection
- [ ] Metrics export (Prometheus)
- [ ] Agent API key management UI
- [ ] Audit logs

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit changes (`git commit -am 'Add feature'`)
4. Push to branch (`git push origin feature/my-feature`)
5. Open a Pull Request

## License

MIT - See LICENSE file

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing documentation in `/docs`
- Review API spec in `docs/API_SPEC.md`
