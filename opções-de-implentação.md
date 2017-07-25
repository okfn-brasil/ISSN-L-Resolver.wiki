Formas de trabalho com OpenAPI:

1. Definindo endpoints no NGINX: a cada endpoint solicitar `index.php?api=tal&out=tal&arg1=aaa&arg2=bbb`.

2. Definindo endpoints no PHP: no NGINX basta rodar `index.php?$uri`, o que delega tudo ao PHP.

3. Definindo endpoints no SQL: no NGINX basta rodar `index.php?$uri`, e o PHP retransmite isso ao SQL. O código de erro é sempre um status HTTP.

O ideal para plug-and-play (sem se preocupar muito com performance) é o *bypass* do NGINX com *bypass* do PHP, opção 3. Fica tudo a centrado num só local, o SQL. 


----

Lembretes

* na hora do NodeJS, https://github.com/vitaly-t/pg-promise/wiki/Common-Mistakes
* old demo-implementation  http://xmlfusion.org/demo/urn-microservice/
* ...


