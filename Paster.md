Pre prácu s pasterom je potrebné prihlásiť sa najskôr do Docker kontajnéra.

`de ckan bash` / `docker exec -it ckan bash`

Spustiteľná binárka pre `paster` sa nachádza v `/usr/local/bin/ckan-paster`. Je pre ňu vytvorený alias, takže sa dá spúšťať iba pomocou `paster`.

# Resubmit súborov do DataStore
Počas práce som narazil na problém, že v DataStore sa nezobrazovali všetky súbory, ktoré som nahral do CKANu. Nahrávanie funguje tak, že najskôr sa použije `FileStore`, ktoré nahrá súbor do CKANu a uloží ho pod nejakou URL adresou. Toto spustí `DataPusher`, ktorź ten súbor vezme a nahrá do `DataStore`. To čo vidí užívateľ na webe je výsledok `DataStore`.

Zatiaľ som neprišiel na iný spôsob ako to riešiť. Pomocou príkazu [paster --plugin=ckan datapusher resubmit -c /etc/ckan/default/ckan.ini](https://docs.ckan.org/projects/datapusher/en/latest/using.html#from-the-command-line).

