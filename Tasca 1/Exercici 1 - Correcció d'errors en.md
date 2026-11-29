Exercici 1 - Correcció d'errors en XML (2 punts)



Els fragments XML següents contenen errors de format. Per a cada fragment:



Indica quants errors hi ha i quins són (descriu-los breument).



Escriu la versió corregida del fragment.



Fragment 1.1 (2 ERRORES)



<? xml version="1.0" encoding="UTF-8"?>



<agenda>

<contacte id=1> /\* **(faltan las comillas en el 1) \*/**

<nom>Pau Ferrer</nom>

<telefon>600 123 456</telefon>

<email>pau@exemple.cat /\* **(falta </email>) \*/**

</contacte>

<Contacte id="2">

<nom>Rita Camps</nom>

<telefon>677 987 654</telefon>

<email>rita@exemple.cat</email>

</contacte>

</agenda>



Fragment 1.2 (2 ERRORES, QUIZAS 3 SI SE CONSIDERA UN ERROR EL ESPACIO ENTRE </dia> y </horari>)



<horari>

<dia nom="Dilluns">

<classe inici="08:00" fi="09:00">Matemàtiques<classe> /\* **falta "/" antes de clase \*/**

<classe inici="09:00" fi="10:00">Anglès</classe>

</dia>

<dia nom=Dimarts> /\* **(faltan las comillas) \*/**

<classe inici="10:00" fi="11:00">Historia</classe>

</dia>



</horari>

