# Setup Complete

This repository has been set up and is ready to use!

## What was configured:

1. **Environment Configuration (.env)**
   - Created `.env` file from `.env.example`
   - Generated secure random values for:
     - `POSTGRES_PASSWORD` - Database password
     - `N8N_ENCRYPTION_KEY` - n8n encryption key
     - `N8N_USER_MANAGEMENT_JWT_SECRET` - JWT secret for user management
   - Set `POSTGRES_USER=n8n_user` and `POSTGRES_DB=n8n`

2. **Directory Structure**
   - Created `shared/` directory for n8n local file access
   - This directory is mounted to `/data/shared` inside the n8n container

## Next Steps:

To start the application, run one of the following commands based on your system:

### For CPU-only systems:
```bash
docker compose --profile cpu up
```

### For Nvidia GPU users:
```bash
docker compose --profile gpu-nvidia up
```

### For AMD GPU users (Linux):
```bash
docker compose --profile gpu-amd up
```

### For Mac / Apple Silicon users:
```bash
docker compose up
```

## Accessing the Application:

Once started, you can access:
- **n8n interface**: http://localhost:5678
- **Qdrant**: http://localhost:6333
- **Ollama**: http://localhost:11434

## First Time Setup:

1. Open http://localhost:5678 to set up n8n (first time only)
2. Open the included workflow: http://localhost:5678/workflow/srOnR8PAY3u4RSwb
3. Wait for Ollama to download Llama3.2 (check docker logs for progress)

For more information, see the [README.md](README.md) file.
