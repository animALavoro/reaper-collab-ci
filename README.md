# reaper-collab-ci

Repository pubblica che contiene **solo i workflow GitHub Actions** per un progetto privato.
Qui non c'è codice: il workflow scarica la repo privata con un token in sola lettura ed esegue i test.

Esiste per usare i minuti gratuiti delle Actions sulle repo pubbliche.
I log dei workflow sono pubblici: gli script di test non devono stampare dati sensibili.

Il workflow si avvia solo a mano (`workflow_dispatch`), quindi solo chi ha accesso in scrittura a questa repo può lanciarlo.
