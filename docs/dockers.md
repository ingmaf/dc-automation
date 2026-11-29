# Nginx

sudo docker compose up
sudo docker compose start

# AWX EE

sudo docker pull quay.io/ansible/awx-ee:latest
sudo docker build --no-cache -f dockers/awx-ee/Dockerfile -t awx-ee:local .

sudo docker run -d --name awx --volume "$PWD/data":/workspace awx-ee:local

sudo docker exec -i awx ansible-galaxy collection list

sudo docker exec awx ansible-inventory -i inventories/production.yml --list | jq .

sudo docker exec -i awx ansible-playbook -i inventories/production.yml playbooks/pre_checks/inventory_interfaces.yml
