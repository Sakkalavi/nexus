
Stop n8n

docker compose -f ./n8n/compose.yml down

Start it again

docker compose -f ./n8n/compose.yml up -d

Upgrade to the latest version

curl -fsSL https://get.n8n.io | sh -s -- --upgrade

Remove n8n and delete its data

docker compose -f ./n8n/compose.yml down -v then rm -rf ./n8n




https://docs.n8n.io/
