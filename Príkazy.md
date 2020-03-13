# CKAN sudo
azmqURxAg3

# Databáza
Pre pripojenie do datbázy:
1. `su - ckan`
2. `docker ps` - id kontajnera
3. `docker exec -it <id kontajnera> bash`
4. `psql -U ckan -W`
5. `azmqURxAg3`

# Github
Pre prácu s Gitom na `sc06` je vždy nutné spustiť ssh agenta.
1. `eval "$(ssh-agent -s)"`
2. `ssh-add ~/.ssh/sc06` 