Formas de trabalho com OpenAPI:

1. Definindo endpoints no NGINX: a cada endpoint solicitar `index.php?api=tal&out=tal&arg1=aaa&arg2=bbb`.

2. Definindo endpoints no PHP: no NGINX basta rodar `index.php?$uri`, o que delega tudo ao PHP.

3. Definindo endpoints no SQL: no NGINX basta rodar `index.php?$uri`, e o PHP retransmite isso ao SQL. O código de erro é sempre um status HTTP.

O ideal para plug-and-play (sem se preocupar muito com performance) é o *bypass* do NGINX com *bypass* do PHP, opção 3. Fica tudo a centrado num só local, o SQL. 


----

lembrete

```sql

CREATE OR REPLACE FUNCTION issn.run_api(
  --
  -- Run an standard API (see Open API definitions) by its name and path-parameters.
  --
	apiname text,  -- a valid api-name (parsed from URI or endpoint)
	apivers text,  -- a valid api-version (parsed from URI or endpoint)
	path text,     -- the URI-path of api's endpint
	out  text DEFAULT 'json'    -- json, xml or txt
)   RETURNS json AS    -- returns HTTP status
$func$
	DECLARE
		status int; -- 200
		defaults json; -- array by apiname
		api text;
	BEGIN   -- do openApi viria mais informações, mas por hora imaginar que só isso.
		apiout_defaults := '{"issn-v1.0.1":["isN","isC","N2C","N2Ns"],"getfrag-v1.0.0":["xx"]}'::json;
		api := apiname||'-v'||	apivers;
		IF apiout_defaults->api IS NULL THEM
			RETRUN erro;
		END IF;
		SELECT array_agg(x) INTO list FROM json_array_elements(apiout_defaults->api) t(x);
...
	END;
$func$ LANGUAGE PLpgSQL IMMUTABLE;

```
 