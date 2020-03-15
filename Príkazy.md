# CKAN sudo
`DIJ356kpdr`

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

# API
Vytvorenie datasetu.
`pkg = sc02.action.package_create(name='elektronabijecky', owner_org='elektronabijecky-zdar-nad-sazavou')`
Name je v tomto pripade url cez ktoru sa k nemu bude pristupovat.