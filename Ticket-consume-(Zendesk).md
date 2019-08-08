## Purpose
Hola, estaria molt xulo poder comprovar quants tickets de suport ha consumit un client en lo que porta de mes.
Poder notificar sobre el consum actual de tickets.

Al costat del side conversation hi veuras una pastilleta amb el tipus de SLA del client (cada client té un tag amb el tipus de SLA que li pertoca) i amb els tickets de suport que han consumit durant el mes vigent.

D'aquesta manera a l'obrir el tiquet puc veure de forma inequívoca quants tickets ha consumit, i sabré que l'haig de notificar.

## Functional
- En cada tiquet obert es mostraràn els tiquets creats en aquell més per el client asociat al tiket.
- El numero total de tiquets "permesos" per cada client va lligat al SLA
- El color del badge dependrà del n tikets restants del total.
- També mostrarà el temps que fa que aquesta dada s'ha mira't.
- S'autorefresca cada 5' i el text de l'ultim refresc cada 1'
- El sistema va lligat a una appID definida de forma fixe
- El sistema te en compte si el tiket té el tag "limittickets"
- El sistema te en compte resta manual del total de tickets fets per el client

## Adicional info
[Issue - Feature request: Avis sobre consum de tickets](https://github.com/joelthorner/TLmanaGer/issues/163)