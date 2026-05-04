# Backend

PHP-based RESTful API for Pacman game score management.

## Setup

### Requirements
- PHP 7.4+

### Running the Development Server

```bash
php -S localhost:8000
```

The server will be available at `http://localhost:8000`

### Endpoints

- `GET /api/health` - Health check
- `GET /api/scores` - Get top 10 scores
- `POST /api/scores` - Submit a new score

### Environment Variables

- `PORT` - Server port (default: 8080)

### Data Storage

Scores are stored in `data/scores.csv` with the following format:
```
NAME|SCORE|TIMESTAMP
```

Each line represents one score entry.

## Development

The API uses plain PHP with no external dependencies. All CORS headers are handled automatically.
