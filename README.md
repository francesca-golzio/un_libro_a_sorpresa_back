# Un libro a sorpresa

repositories:<br>
`un_libro_a_sorpresa_back`<br>
`un_libro_a_sorpresa_front` *( coming soon )*

Questo è il progetto di **un e-commerce che vende esperienze di lettura aumentata**: **un libro a sorpresa**, scelto dai librai sulla base delle **preferenze** dell'utente, tante **espansioni digitali** per arricchire la lettura e un segnalibro. L'utente può scegliere tra tre **diverse modalità di acquisto**: singolo, regalo, abbonamento. Le box sono, inoltre, personalizzabili con **più opzioni di packaging** e con l'**aggiunta di altri prodotti** a tema. 

## Scelte tecniche
Queste scelte cercano di tenere insieme diverse necessità: allinearsi agli standard, partire dalla propria base per ampliare stack e conoscenze (ma senza esagerare). Ho cercato di tenere in conto fin da subito tutto il processo perché so che le scelte tecniche e architetturali condizionano anche le fasi del progetto successive allo sviluppo.

<table>
    <tr>
        <th colspan=2>Architettura</th>
    </tr>
    <tr>
        <td colspan=2>Due repository separate:
            <ul>
                <li>SPA React, per il front-end e l'interfaccia utente/cliente</li>
                <li>Back-office Laravel, per il gestionale e gli endpoint API</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>🟢 PRO</td>
        <td>🔴 CONTRO</td>
    </tr>
    <tr>
        <td>
            <ul>
                <li>configurazione molto diffussa nei progetti reali</li>
                <li>esercitarsi con un'API indipendente</li>
                <li>(imparare a deployare con stack diversi)</li>
            </ul>
        </td>
        <td>
            <ul>
                <li>CORS da configurare</li>
                <li>cookie tra sottodomini</li>
                <li>due deploy necessari</li>
            </ul>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Frontend ~ SPA React</th>
    </tr>
    <tr>
        <td>
            <ul>
                <li><b>Vite</b>, standard per progetti moderni</li>
                <li>
                    <b>Javascript</b> come linguaggio                    
                    <br>🟢 già nello stack
                    <br>🔴 la scelta più moderna sarebbe TypeScript
                </li>
                <li><b>React Router</b>, libreria standard per la navigazione</li>
                <li>
                    <b>Axios</b> per le chiamate API
                    <br>🟢 scrittura più agevole delle chiamate API (anche con cookie), gestione centralizzata degli errori
                </li>
                <li>
                    <b>TanStack Query</b> per la gestione lato client dei dati che vengono dal server
                    <br>🟢 gestione più efficiente dei dati e delle query, riduce errori di configurazione manuale
                    <br>🔴 da imparare
                </li>
                <li><b>Context</b> per la gestione dei dati che vivono nel client</li>
            </ul>
        </td>
    </tr>
</table>


<table>
    <tr>
        <th>Backend ~ gestionale e API</th>
    </tr>
    <tr>
        <td>
            <ul>
                <li>
                    <b>Laravel (PHP)</b>                     
                    <br>🟢 già nello stack, possiede feature native per migrazioni, factory, validazione, policy, code e un ecosistema pensato per questo tipo di prodotto
                    <br>🔴 condiziona le scelte di deploy perché non tutti i server supportano il linguaggio PHP
                </li>
                <li>
                    <b>Breeze</b>                     
                    <br>🟢 autenticazione già scritta (e test relativi)
                    <br>🔴 da imparare la configurazione con API (necessaria per l'auth nella SPA separata)
                </li>
                <li>
                    <b>Sanctum</b>, con cookie di sessione                  
                    <br>🟢 ecosistema Laravel, gestire l'auth in maggior sicurezza
                    <br>🟡 frontend e backend devono stare sullo stesso dominio principale, è in linea con i requisiti di un .dev con sottodomini
                    <br>🔴 da imparare
                </li>
                <li>
                    <b>Spatie permission</b>                     
                    <br>🟢 standard se ruoli e permessi nel DB, gestisce le middleware role based
                    <br>🔴 da imparare, restano comunque da gestire policy e form request
                </li>
                <li>
                    <b>MySQL</b> (anche per i test) come database relazionale
                    <br>🟢 permette CHECK, NULL compatibile con enum e unique
                    <br>🔴 lo standard per Laravel sarebbe SQLite
                </li>
                <li>
                    <b>Pest</b>                     
                    <br>🟢 standard moderno per il testing in Laravel, sintassi più immediata di PHPUnit
                    <br>🔴 da imparare
                </li>
            </ul>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Pagamenti</th>
    </tr>
    <tr>
        <td>
            <ul>
                <li>
                    <b>Stripe</b>, in modalità test                     
                    <br>🟢 standard per nuovo e-commerce, ampia documentazione
                    <br>🔴 da imparare
                </li>
                <li>
                    <b>Stripe Checkout</b> (checkout ospitato in MVP)
                    <br>🟢 dati delle carte gestiti esternamente da Stripe
                    <br>🔴 da imparare
                </li>
                <li>
                    <b>Webhook di Stripe</b> come fonte di verità sui pagamenti
                    <br>🟢 maggiore sicurezza
                    <br>🔴 da imparare
                </li>
                <li>
                    <b>Laravel Cashier</b> solo per gli abbonamenti (fuori MVP)
                    <br>🟢 ecosistema Laravel
                    <br>🔴 da imparare
                </li>
            </ul>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th>Hosting</th>
    </tr>
    <tr>
        <td>
            Ho iniziato a guardarmi in giro, ma non ho ancora preso una decisione definitiva, ho capito che
            <ul>
                <li>dovrò tener conto non solo dello stack, ma anche dei costi e del livello di manutenzione richiesto dalle varie soluzioni</li>
                <li>deployare la SPA React sarà relativamente semplice ed economico</li>
                <li>deployare un progetto in PHP è un po' più complicato perché le scelte, soprattutto se a basso costo, sono un po' limitate</li>
            </ul>
        </td>
    </tr>
</table>