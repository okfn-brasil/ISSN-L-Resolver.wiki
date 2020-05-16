```sql
-- src/step2-lib.before.sql
DROP  FUNCTION issn.format(text);
DROP  FUNCTION issn.isc(text);
DROP  FUNCTION issn.isn(integer);
DROP  FUNCTION issn.isn(text);

DROP  FUNCTION issn.n2c(integer);

DROP  FUNCTION issn.n2c(text);

DROP  FUNCTION issn.n2ns(integer);

DROP  FUNCTION issn.n2ns(text);

DROP  FUNCTION issn.n2ns_formated(integer);

DROP  FUNCTION issn.n2ns_formated(text);

DROP  FUNCTION issn.info(integer);

DROP  FUNCTION issn.info(text);
