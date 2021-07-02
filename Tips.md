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
/routes/fx/updateInformants/
/routes/fx/updateEvents/
```