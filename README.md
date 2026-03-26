# Docker Workshop - NYC Taxi Data Pipeline

This project demonstrates a complete data pipeline using Docker, Docker Compose, and PostgreSQL to process and analyze NYC taxi trip data. It includes containerized services for data ingestion, storage, and visualization.

## Overview

The Docker Workshop project is designed to showcase modern data engineering practices with containerization. It includes:

- A PostgreSQL database for storing NYC taxi trip data
- A pgAdmin interface for database management
- A Python-based data ingestion pipeline
- Docker and Docker Compose configurations for easy deployment
- Parquet file processing capabilities

## Project Structure

```
├── pipeline/                 # Main application directory
│   ├── Dockerfile           # Container definition for data ingestion
│   ├── docker-compose.yaml  # Multi-container orchestration
│   ├── ingest_data.py       # Main data ingestion script
│   ├── main.py              # Basic application entry point
│   ├── pipeline.py          # Simple pipeline example
│   ├── pyproject.toml       # Python project dependencies
│   ├── convention.txt       # Command examples and conventions
│   ├── .python-version      # Python version specification
│   └── README.md            # Placeholder README
├── test/                    # Test directory
│   ├── pipeline.py          # Test pipeline script
│   ├── file1.txt            # Sample test files
│   ├── file2.txt
│   └── file3.txt
└── README.md                # This file (main project documentation)
```

## Prerequisites

Before running this project, ensure you have the following installed:

- Docker Desktop or Docker Engine
- Docker Compose
- Python 3.13 or higher (optional, for local development)

## Quick Start

### Option 1: Using Docker Compose (Recommended)

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd docker-workshop
   ```

2. Navigate to the pipeline directory:
   ```bash
   cd pipeline
   ```

3. Start the services:
   ```bash
   docker compose up -d
   ```

4. Verify the services are running:
   ```bash
   docker compose ps
   ```

5. Access pgAdmin at http://localhost:8085 with credentials:
   - Email: admin@admin.com
   - Password: root

6. Connect to PostgreSQL using the following connection details:
   - Host: localhost
   - Port: 5432
   - Database: ny_taxi
   - Username: root
   - Password: root

### Option 2: Manual Setup with Individual Containers

1. Create a Docker network:
   ```bash
   docker network create pg-network
   ```

2. Run PostgreSQL container:
   ```bash
   docker run -d \
     --name pgdatabase \
     --network=pg-network \
     -e POSTGRES_USER=root \
     -e POSTGRES_PASSWORD=root \
     -e POSTGRES_DB=ny_taxi \
     -v ny_taxi_postgres_data:/var/lib/postgresql \
     -p 5432:5432 \
     postgres:18
   ```

3. Run pgAdmin container:
   ```bash
   docker run -d \
     --name pgadmin \
     --network=pg-network \
     -e PGADMIN_DEFAULT_EMAIL=admin@admin.com \
     -e PGADMIN_DEFAULT_PASSWORD=root \
     -v pgadmin_data:/var/lib/pgadmin \
     -p 8085:80 \
     dpage/pgadmin4
   ```

## Data Ingestion Pipeline

### Building the Ingestion Container

1. Navigate to the pipeline directory:
   ```bash
   cd pipeline
   ```

2. Build the Docker image:
   ```bash
   docker build -t taxi_ingest:v001 .
   ```

### Running the Data Ingestion

Once your PostgreSQL database is running, you can run the data ingestion pipeline:

```bash
docker run -it \
  --network=pipeline_default \
  taxi_ingest:v001 \
    --pg-user=root \
    --pg-pass=root \
    --pg-host=pgdatabase \
    --pg-port=5432 \
    --pg-db=ny_taxi \
    --target-table=yellow_taxi_trips \
    --year=2021 \
    --month=1 \
    --chunksize=100000
```

**Note**: Replace `pipeline_default` with your actual network name if it differs.

### Local Data Ingestion (Alternative)

You can also run the ingestion locally if you have Python and dependencies installed:

```bash
# Navigate to pipeline directory
cd pipeline

# Install dependencies using uv
uv sync

# Run the ingestion script
uv run python ingest_data.py \
  --pg-user=root \
  --pg-pass=root \
  --pg-host=localhost \
  --pg-port=5432 \
  --pg-db=ny_taxi \
  --target-table=yellow_taxi_trips \
  --year=2021 \
  --month=1 \
  --chunksize=100000
```

## Services

### PostgreSQL Database
- Image: postgres:18
- Database: ny_taxi
- User: root
- Password: root
- Port: 5432

### pgAdmin
- Image: dpage/pgadmin4
- Admin Email: admin@admin.com
- Admin Password: root
- Port: 8085
- Access: http://localhost:8085

## Data Source

The data ingestion pipeline downloads NYC taxi trip data from the DataTalksClub repository:
- URL: https://github.com/DataTalksClub/nyc-tlc-data/releases/download/yellow/yellow_tripdata_YEAR-MONTH.csv.gz
- The data includes fields such as vendor ID, passenger count, trip distance, pickup/dropoff times, and payment information.

## Configuration

### Environment Variables

The services use the following environment variables:

**PostgreSQL:**
- POSTGRES_USER: Database username (default: root)
- POSTGRES_PASSWORD: Database password (default: root)
- POSTGRES_DB: Database name (default: ny_taxi)

**pgAdmin:**
- PGADMIN_DEFAULT_EMAIL: Admin email (default: admin@admin.com)
- PGADMIN_DEFAULT_PASSWORD: Admin password (default: root)

### Docker Compose Services

The `docker-compose.yaml` defines two services:

1. **pgdatabase**: PostgreSQL database server
2. **pgadmin**: Web-based database administration tool

## Dependencies

The project uses the following key dependencies:

- **Python 3.13**: Programming language
- **pandas**: Data manipulation library
- **SQLAlchemy**: Database toolkit
- **psycopg2-binary**: PostgreSQL adapter
- **PyArrow**: Columnar data library for Parquet support
- **tqdm**: Progress bar for data processing
- **Click**: Command-line interface creation kit
- **uv**: Fast Python package installer and resolver

## Development

### Setting up the Development Environment

1. Navigate to the pipeline directory:
   ```bash
   cd pipeline
   ```

2. Install dependencies:
   ```bash
   uv sync
   ```

3. Activate the virtual environment:
   ```bash
   source .venv/bin/activate  # On Linux/Mac
   # or
   .venv\Scripts\activate     # On Windows
   ```

### Running Tests

To run the test pipeline:

```bash
cd test
python pipeline.py 10
```

This will create an output file named `output_day_10.parquet`.

## Troubleshooting

### Common Issues

1. **Port Already in Use**: If ports 5432 or 8085 are already in use, stop conflicting services or change the port mappings in `docker-compose.yaml`.

2. **Database Connection Issues**: Ensure containers are on the same network when using Docker Compose or manual setup.

3. **Memory Issues**: Large datasets may require increasing Docker's memory allocation.

4. **Permission Issues**: Ensure Docker has necessary permissions to create volumes and networks.

### Useful Commands

```bash
# Check running containers
docker ps

# View logs for a specific service
docker logs <container_name>

# Stop all services
docker compose down

# Remove volumes (WARNING: This will delete all data)
docker compose down -v

# Check Docker networks
docker network ls

# Execute commands inside a running container
docker exec -it <container_name> /bin/bash
```

## Security Considerations

- Default passwords are used for demonstration purposes. Change them in production.
- The PostgreSQL database is exposed on localhost; restrict access as needed.
- Consider using Docker secrets for sensitive information in production environments.

## License

This project is open-source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.