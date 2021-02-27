Por enquanto estamos fazendo o processo de exportação de dados manualmente.
Aqui vamos deixar registrado o passo a passo por base de dados.

## Prefeitura

### Licitações

Aqui a _query_ para exportação dos dados das licitações (tabela `datasets_cityhallbid`).
Cada licitação pode ter eventos (histórico). Os eventos ficam na tabela `datasets_cityhallbidevent`.

Nessa _query_ selecionamos a licitação e colocamos seus eventos em um JSON na coluna `events`.

```
select
	bid.*,
	json_agg(
            json_build_object(
                'published_at', event.published_at, 
                'summary', event.summary
			)
        ) as events 
from public.datasets_cityhallbid bid
LEFT JOIN public.datasets_cityhallbidevent event ON (bid.id = event.bid_id)
GROUP by bid.id;
```
