## Statistik

`sudo docker exec $(sudo docker ps -q --filter name=r-dioe-db-dioe-db-app-1) python3.5 /home/docker/code/app/manage.py create_statistic`

## Materialized View für Annosent aktuallisieren

`sudo docker exec $(sudo docker ps -q --filter name=r-dioe-db-dioe-db-app-1) python3.5 /home/docker/code/app/manage.py refresh_adhocsentences`

## Tokenreihung aller Transkripte aktuallisieren:
docker shell:
```
cd home/docker/code/app
python3.5 manage.py shell

import AnnotationsDB.models as adbmodels
from AnnotationsDB.funktionenAnno import resetTranskriptTokenReihung
for aTranscript in adbmodels.transcript.objects.all():
	print('resetTranskriptTokenReihung', aTranscript.pk)
	resetTranskriptTokenReihung(aTranscript.pk)
```

Update für Events/Informanten Verknüpfung zu Transkripte:
```
/routes/fx/updateEvents/
```

## Anonymisieren
### Transkripte
docker shell:
```
cd home/docker/code/app
python3.5 manage.py anno_anonym
```
### Aufgaben
docker shell:
```
cd home/docker/code/app
python3.5 manage.py auf_anonym
```