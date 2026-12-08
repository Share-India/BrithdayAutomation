# n8n automation (Share India poster workflows)

## Server first-time setup
    git clone https://github.com/YOUR_USERNAME/n8n-automation.git
    cd n8n-automation
    cp .env.example .env && nano .env      # set DOMAIN and N8N_ENCRYPTION_KEY
    docker compose up -d
    docker compose exec -u node n8n n8n import:workflow --input=/files/workflows/birthday-posters.json

## Update after changing the workflow on GitHub
    cd ~/n8n-automation
    git pull
    docker compose exec -u node n8n n8n import:workflow --input=/files/workflows/birthday-posters.json

## Update n8n itself
    docker compose pull && docker compose up -d
