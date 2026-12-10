# ComputerCenterShop — pràctica integradora RA2
> **Plantilla de l'equip.** Copieu aquest fitxer al vostre repositori de treball i completeu-lo a mesura que avanceu. No inclou solucions de codi: les decisions, proves i explicacions han de ser vostres.

## Fitxa de l'equip

- Integrants: Hugo Limoso Pascual, Yoselin Montserrat Necpas Sandoval i Nerea Diego Aldazabal
- Repositori compartit: https://github.com/HugoLimoPasc/ComputerCenterShop_v1_javafx_starter_HLNDYN
- Branca de treball habitual: 'main'
- Data d'inici: 2026-11-10
- Última actualització: 2026-12-10

## Propòsit del projecte

En aquesta pràctica desenvolupem una aplicació Java que accedeix a una base de dades relacional amb JDBC. Treballem sobre el projecte *starter* indicat pel professorat i fem servir el backlog RA2 per organitzar les tasques, els commits, les proves i les decisions tècniques.

El repositori ha de mostrar el procés de treball real de l'equip. No es tracta només d'arribar a una aplicació que s'executi: també cal poder explicar què s'ha canviat, com s'ha comprovat i per què la decisió correspon a cada *issue*.

## Punt de partida

- Repositori *starter* utilitzat: https://github.com/Bemen3-LLHB/ComputerCenterShop_v1_javafx_starter.git
- Gestor de base de dades relacional utilitzat: H2 2.2.224
- Connector utilitzat: JDBC de H2 (`org.h2.Driver`)
- Entorn de desenvolupament: Eclipse, Java 25, JavaFX 25.0.4 i Maven
- Comandament o acció que fem servir per comprovar l'execució: Eclipse → Run As → Maven build... → `clean javafx:run`
- Connexió amb la base de dades H2 es configura amb aquestes dades: URL: jdbc:h2:./data/computercenter_v1_starter;AUTO_SERVER=FALSE.→ Usuari: sa → Contrasenya: buida
- Issues de codi treballades: RA2-ISSUE-04, RA2-ISSUE-05, RA2-ISSUE-06, RA2-ISSUE-07,RA2-ISSUE-08, RA2-ISSUE-09.	

> No incorporeu ORM, Hibernate, ObjectDB, MongoDB, serveis externs ni persistència principal en fitxers. Aquests elements no formen part de RA2.

## Com treballem cada *issue*

1. Llegim l'objectiu i els criteris d'acceptació de l'*issue*.
2. Acordem què ha de canviar i qui inicia la feina.
3. Fem canvis petits i comprensibles, amb *commits* que expliquin la decisió.
4. Provem el comportament esperat i en guardem una evidència.
5. Actualitzem aquest README amb el resultat, la prova i l'enllaç al *commit* o a la *pull request*.
6. Tanquem l'*issue* només quan l'equip pot explicar individualment la solució aplicada.

## Progrés del backlog

Marqueu una tasca quan la prova i el rastre al repositori estiguin recollits. Els enllaços apunten a l'enunciat, no a una solució.

### M1 · Base JDBC operativa

- [x] [RA2-ISSUE-01 · Preparar el projecte JDBC](issues/RA2-ISSUE-01-preparar-projecte-jdbc.md)
- [x] [RA2-ISSUE-02 · Connector, URL i connexió](issues/RA2-ISSUE-02-revisar-connector-url-connexio.md)
- [x] [RA2-ISSUE-03 · Estructura relacional](issues/RA2-ISSUE-03-crear-estructura-relacional.md)

### M2 · Operacions relacionals principals

- [x] [RA2-ISSUE-04 · Inserció de dades](issues/RA2-ISSUE-04-inserir-producte-preparedstatement.md)
- [x] [RA2-ISSUE-05 · Actualització d'estoc](issues/RA2-ISSUE-05-actualitzar-estoc.md)
- [x] [RA2-ISSUE-06 · Eliminació controlada](issues/RA2-ISSUE-06-eliminar-producte-controlat.md)
- [x] [RA2-ISSUE-07 · Consultes i resultats](issues/RA2-ISSUE-07-consultar-inventari-resultset.md)

### M3 · Robustesa JDBC

- [x] [RA2-ISSUE-08 · Tancament de recursos](issues/RA2-ISSUE-08-tancar-recursos.md)
- [x] [RA2-ISSUE-09 · Transaccions](issues/RA2-ISSUE-09-transaccio-commit-rollback.md)
- [x] [RA2-ISSUE-10 · Procediment amb paràmetres](issues/RA2-ISSUE-10-procediment-parametres.md)
- [x] [RA2-ISSUE-11 · Errors de connexió i operacions](issues/RA2-ISSUE-11-errors-connexio-recursos.md)

### M4 · Documentació i tancament

- [x] [RA2-ISSUE-12 · Documentar l'execució i la configuració](issues/RA2-ISSUE-12-documentar-execucio-configuracio.md)
- [x] [RA2-ISSUE-13 · Preparar el lliurament de la pràctica](issues/RA2-ISSUE-13-lliurament-practica-integradora.md)

## Registre de treball

Dupliqueu aquest bloc per a cada *issue* que completeu. Escriviu amb les vostres paraules i enllaceu només proves i *commits* del vostre repositori.

### RA2-ISSUE-01 · *Preparar projecte JDBC local*

- Estat: **comprovat**
- Persona que l'ha iniciat: **Nerea Diego**
- Problema inicial: **El projecte estava sense configurar ni executar.**
- Decisió aplicada: **Hem decidit revisar la configuració del pom.xml, i hem executat el projecte.**
- Canvis fets: **No hem fet ningun canvia.**
- Prova realitzada:**Hem executat el programa i em vist que si funciona, fent un maven build i hem posat clean javafx:run perque arrenqui.**
- Evidència:**Aquesta es la ruta ComputerCenterShop_v1_javafx_starter_HLNDYN\img\ISSUE-01**
- *Commit* o *pull request*: **7df597b**
- Explicació individual: **He revisat la configuració inicial del projecte, les dependències JDBC i l'execució de la demo per identificar el primer issue pendent.**
- Ús d'IA, si n'hi ha hagut: **.**

### RA2-ISSUE-02 · *Implementar connector, URL i connexio*

- Estat: **comprovat**
- Persona que l'ha iniciat: **Nerea**
- Problema inicial: **L'aplicació no podia connectar-se a la base de dades perquè el mètode connect() no estava implementat.**
- Decisió aplicada: **Hem implementat la connexió JDBC utilitzant, conn = DriverManager.getConnection(url, user, password);**
- Canvis fets: **Hem modificat el fitxer ProductDaoImplJDBC.java]**
- Prova realitzada: **Hem executat l'aplicació i la connexió ja no mostra l'error RA2-ISSUE-02**
- Evidència: **Aquesta es la ruta ComputerCenterShop_v1_javafx_starter_HLNDYN\img\ISSUE-02**
- *Commit* o *pull request*: **10335e4**
- Explicació individual: **He implementat el mètode connect() per crear la connexió JDBC amb H2 utilitzant DriverManager.**
- Ús d'IA, si n'hi ha hagut: **.**

### RA2-ISSUE-03 · Implementar estructura relacional

- Estat: **comprovat**.
- Persona que l'ha iniciat: Hugo Limoso Pascual.
- Problema inicial: 'initSchema()' no estava implementat.
- Decisió aplicada: Crear l'esquema amb DDL, 'Statement' i 'try-with-resources'.
- Canvis fets: A 'src/dao/ProductDaoImplJDBC.java' es creen 'products', 'inventory_history' amb clau forana i l'àlies 'STOCK_ALERT_LIMIT'. El seed només s'insereix si 'products' és buida.
- Prova realitzada: Hem iniciat l'aplicació i comprovat amb H2 les dues taules, l'àlies amb 'SCRIPT NODATA' i els tres productes inicials sense duplicats després de reinicialitzar.
- Evidència: Missatge «Estructura relacional inicialitzada» i comprovacions a H2 descrites en aquest apartat. No hi ha captures enllaçades.
- *Commit* o *pull request*: [19a68f4](https://github.com/HugoLimoPasc/ComputerCenterShop_v1_javafx_starter_HLNDYN/commit/19a68f4).
- Explicació individual: Creació de taules, clau forana, àlies, seed i tancament automàtic de recursos.
- Ús d'IA: ChatGPT ha proposat codi i ajudat a resoldre errors. Hem comprovat el resultat amb Eclipse i H2. Cal confirmar amb el professorat si la proposta de codi és compatible amb IA-1.

### RA2-ISSUE-04 · Implementar insercio amb PreparedStatement

- Estat: **comprovat**.
- Persona que l'ha iniciat: Hugo Limoso Pascual.
- Problema inicial: insertProduct() no estava implementat i no es podien inserir productes a la base de dades.
- Decisió aplicada: Implementar la inserció de productes amb PreparedStatement i try-with-resources, utilitzant una consulta parametritzada.
- Canvis fets: A src/dao/ProductDaoImplJDBC.java s'ha implementat el mètode insertProduct(). S'han afegit validacions per evitar noms duplicats o buits, preus negatius, estoc negatiu i productes nuls. El mètode retorna - les files afectades amb executeUpdate().
- Prova realitzada: Hem inserit productes des de l'aplicació i comprovat amb H2 que es guarden correctament. També hem comprovat que no es permeten noms duplicats, preus negatius ni estoc negatiu.
- Evidència: Captures de pantalla guardades a img/ISSUE-04.
- Commit o pull request: [84eefcd](https://github.com/HugoLimoPasc/ComputerCenterShop_v1_javafx_starter_HLNDYN/commit/84eefcd).
- Explicació individual: Funcionament del PreparedStatement, assignació de paràmetres, validació de dades, retorn de files afectades i tancament automàtic de recursos.
- Ús d'IA: ChatGPT ha ajudat a implementar el mètode i les validacions. Hem comprovat el funcionament amb Eclipse i H2.

### RA2-ISSUE-05 · [*Implementar actualització d'estoc*]

- Estat: **comprovat**
- Persona que l'ha iniciat: **[Yoselin Necpas]**
- Problema inicial: **[El mètode updateStock() no estava implementat i no permetia modificar l'estoc dels productes a la base de dades.]**
- Decisió aplicada: **[Hem decidit utilitzar una consulta SQL UPDATE amb PreparedStatement per actualitzar el camp stock i modificar automàticament la disponibilitat (available) segons les unitats disponibles.]**
- Canvis fets: **[He fet als canvis al fitxer ProductDaoImplJDBC.java, també he implementat el mètode updateStock() i s'ha afegit l'import de PreparedStatement.]**
- Prova realitzada: **[He provat l'actualització de l'estoc d'un producte. En establir l'estoc a 0, el camp available passa a false, i quan l'estoc és superior a 0, passa a true.]**
- Evidència: **[Aquesta es la ruta ComputerCenterShop_v1_javafx_starter_HLNDYN\img\ISSUE-06 i es pot veure el missatge de que l'estoc ha sigut actulitzat.]**
- *Commit* o *pull request*: **[]**
- Explicació individual: **[El funcionament de PreparedStatement, l'ús dels paràmetres amb setInt(), setBoolean() i setString(), i el retorn de executeUpdate() per saber quantes files s'han modificat.]**
- Ús d'IA, si n'hi ha hagut: **[En el meu cas l'he utilitzat per rebre orientació sobre la implementació de updateStock i s'ha revisat el codi i s'ha comprovat el funcionament de la implementació]**

### RA2-ISSUE-06 · [*Implementar eliminacio controlada*]

- Estat: **comprovat**
- Persona que l'ha iniciat: **Nerea Diego**
- Problema inicial: **El mètode `deleteProduct()` no estava implementat i no es podien eliminar productes de la base de dades.**
- Decisió aplicada: **Utilitzar un `PreparedStatement` amb una consulta SQL `DELETE` parametritzada.**
- Canvis fets: **He implementat el mètode `deleteProduct(String name)` per eliminar productes pel nom i retornar el nombre de files afectades.**
- Prova realitzada: **He eliminat el producte "SSD 1TB" i he verificat amb la consulta `SELECT * FROM PRODUCTS` que ja no apareix a la taula.**
- Evidència: **Aquesta es la ruta ComputerCenterShop_v1_javafx_starter_HLNDY\img\ISSUE-06**
- *Commit* o *pull request*: **c6e0177**
- Explicació individual: **He implementat l'eliminació controlada de productes mitjançant JDBC.**
- Ús d'IA, si n'hi ha hagut: **.**

### RA2-ISSUE-07 · [*Implementar consultes i mapatge ResultSet*]

- Estat: **comprovat**
- Persona que l'ha iniciat: **[Yoselin Necpas]**
- Problema inicial: **[Els mètodes getInventory(), findProductByName() i mapProduct() no estaven implementats i no permetien consultar els productes de la base de dades ni obtenir-los com a objectes Product.]**
- Decisió aplicada: **[Hem decidit utilitzar consultes SQL amb PreparedStatement i ResultSet per poder consultar els productes de la base de dades i transformar les dades obtingudes en objectes Product.]**
- Canvis fets: **[He fet els canvis al fitxer ProductDaoImplJDBC.java. He implementat els mètodes getInventory(), findProductByName() i mapProduct(), i també he afegit els imports necessaris de PreparedStatement i Amount.]**
- Prova realitzada: **[He provat la consulta de tots els productes de l'inventari i també la cerca d'un producte pel seu nom. He comprovat que les dades es recuperen correctament i es transformen en objectes Product.]**
- Evidència: **[Aquesta es la ruta ComputerCenterShop_v1_javafx_starter_HLNDYN\img\ISSUE-07]**
- *Commit* o *pull request*: **[]**
- Explicació individual: **[ El funcionament de PreparedStatement i ResultSet, com es recorren els resultats amb while (rs.next()), com es transformen les dades en objectes Product amb mapProduct() i com es tanquen els recursos amb try-with-resources.]**
- Ús d'IA, si n'hi ha hagut: **[ En el meu cas l'he utilitzat per rebre orientació sobre la implementació dels tres mètodes, sobretot per transformar les dades del ResultSet en objectes Product i solucionar alguns errors que m'han aparegut.]**

### RA2-ISSUE-08 · Implementar tancament segur de recursos

- Estat: **comprovat**.
- Persona que l'ha iniciat: Hugo Limoso Pascual.
- Problema inicial: Calia revisar que tots els recursos JDBC es tanquessin correctament.
- Decisió aplicada: Utilitzar try-with-resources per garantir el tancament automàtic dels recursos.
- Canvis fets: A src/dao/ProductDaoImplJDBC.java s'han revisat els mètodes initSchema() i insertProduct(). S'ha modificat disconnect() perquè la connexió quedi a null després de tancar-la.
- Prova realitzada: S'ha revisat el codi per comprovar el tancament dels recursos JDBC. Pendent de comprovar el tancament de la connexió des del servei.
- Evidència: Revisió dels mètodes initSchema(), insertProduct() i disconnect() i del patró try-with-resources.
- *Commit* o *pull request*: **68c1041**.
- Explicació individual: Tancament automàtic de Statement, PreparedStatement i ResultSet, i tancament segur de la connexió.
- Ús d'IA: ChatGPT ha ajudat a revisar el codi i ha proposat una millora del mètode disconnect().


### RA2-ISSUE-09 · Implementar transacció commit/rollback

- Estat: **comprovat**.
- Persona que l'ha iniciat: Hugo Limoso Pascual.
- Problema inicial: El mètode registerStockChange() no estava implementat.
- Decisió aplicada: Utilitzar una transacció JDBC per actualitzar l'estoc i registrar el canvi a l'historial.
- Canvis fets: A src/dao/ProductDaoImplJDBC.java s'ha implementat el mètode registerStockChange(). Es guarda el valor anterior d'autoCommit, es desactiva, es busca el producte, s'actualitza l'estoc i s'insereix el registre a inventory_history. Es fa commit si tot va bé i rollback si hi ha un error SQL. Al finally es restaura el valor anterior d'autoCommit.
- Prova realitzada: Hem comprovat que el commit actualitza l'estoc i registra el canvi a l'historial. En provocar un error controlat, el rollback recupera l'estoc anterior i no afegeix cap registre. També hem comprovat que es restaura autoCommit.
- Evidència: Captures de les proves de commit, rollback i restauració d'autoCommit (img/ISSUE-09; pendent de verificar els fitxers).
- *Commit* o *pull request*: Pendent d'afegir l'identificador.
- Explicació individual: Funcionament de les transaccions JDBC, commit, rollback i restauració d'autoCommit.
- Ús d'IA: ChatGPT ha ajudat a revisar el codi i a redactar aquest apartat.

### RA2-ISSUE-10 · Implementar procediment o àlies amb paràmetres

- Estat: **comprovat**.
- Persona que l'ha iniciat: Hugo Limoso Pascual.
- Problema inicial: El mètode evaluateStockAlertWithProcedure() no estava implementat.
- Decisió aplicada: Utilitzar CallableStatement per cridar l'àlies STOCK_ALERT_LIMIT creat a la ISSUE-03.
- Canvis fets: A src/dao/ProductDaoImplJDBC.java s'ha implementat el mètode evaluateStockAlertWithProcedure(), registrant el paràmetre de sortida i assignant el paràmetre d'entrada. També s'ha afegit una validació per evitar valors d'estoc negatius i s'ha utilitzat try-with-resources.
- Prova realitzada: Hem comprovat l'àlies amb SCRIPT NODATA i hem provat l'alerta amb estoc 3, sense alerta amb estoc 5 i l'error amb estoc negatiu.
- Evidència: Captures de les proves a img/ISSUE-10 (pendent de verificar els fitxers).
- *Commit* o *pull request*: **[0383a4b]**.
- Explicació individual: Funcionament del CallableStatement, assignació dels paràmetres d'entrada i sortida, interpretació del resultat i tancament automàtic dels recursos.
- Ús d'IA: ChatGPT ha ajudat a implementar la crida JDBC i a entendre el funcionament dels paràmetres.

### RA2-ISSUE-11 · Millorar errors de connexió i operacions

- Estat: **comprovat**.
- Persona que l'ha iniciat: Hugo Limoso Pascual.
- Problema inicial: Els missatges d'error no sempre eren prou clars i la connexió podia quedar oberta si fallava la inicialització de la base de dades.
- Decisió aplicada: Millorar els missatges d'error i conservar les excepcions originals.
- Canvis fets: S'ha modificat connect() a ProductDaoImplJDBC.java, el constructor de ProductJdbcService.java i la gestió d'errors de ShopController.java. També s'ha afegit el tancament de la connexió en cas d'error SQL durant la inicialització.
- Prova realitzada: Hem comprovat una URL incorrecta, nom buit, producte duplicat i valor numèric incorrecte. Després dels errors hem comprovat que l'aplicació continua funcionant.
- Evidència: Captures de les proves a img/ISSUE-11 (pendent de verificar els fitxers).
- *Commit* o *pull request*: **7ad12a5**.
- Explicació individual: Gestió d'excepcions amb try-catch, missatges d'error comprensibles, conservació de la causa original i tancament de la connexió en cas d'error.
- Ús d'IA: ChatGPT ha ajudat a revisar el codi i ha proposat millores en la gestió d'errors.

### RA2-ISSUE-12 · Documentar execució i configuració

- Estat: **comprovat**
- Persona que l'ha iniciat: **Yoselin Necpas**
- Problema inicial: ** En aquest cas faltar documentar de manera clara com configurar i executar el projecte, quin connector utilitza i quines limitacions té la pràctica.**
- Decisió aplicada: **Hem decidit completar el README amb la informació necessària per poder executar el projecte i entendre com funciona la connexió amb la base de dades.**
- Canvis fets: **He actualitzat la documentació del README.md, afegint informació sobre la configuració de Java, JavaFX, Maven i H2, el connector JDBC utilitzat i les instruccions per executar l'aplicació des d'Eclipse. També hem indicat les issues de codi treballades i les tecnologies que no formen part de la pràctica.**
- Prova realitzada: **He revisat les instruccions del README i he comprovat que el projecte es pot executar des d'Eclipse amb l'opció Maven build i el comandament clean javafx:run.**
- Evidència: **README.md del repositori, apartats «Punt de partida», on es troba la informació de configuració, execució i limitacions del projecte.**
- Commit o pull request: **[]**
- Explicació individual: **He documentat els passos necessaris per executar el projecte, la configuració de la connexió JDBC amb H2 i les limitacions que hem de respectar en aquesta pràctica.**
- Ús d'IA, si n'hi ha hagut: **En el meu cas he utilitzat ChatGPT per rebre orientació sobre quina informació havia d'incloure a la documentació i com acabar d'organitzar-la.**

### RA2-ISSUE-13 · Lliurament-practica-integradora

- Estat: **comprovat**
- Persona que l'ha iniciat: **Nerea Diego**
- Problema inicial: **Calia fer una revisió final del projecte abans de preparar el lliurament de la pràctica.**
- Decisió aplicada: **.**
- Canvis fets: **He revisat el codi, el README i les evidències de les diferents issues abans de preparar el lliurament.**
- Prova realitzada: **Hem executat el projecte amb clean javafx:run i hem revisat el funcionament de les operacions principals de l'aplicació**
- Evidència: **Captures i proves guardades a les carpetes de les diferents issues del projecte.**
- Commit o pull request: **7ad12a5** 
- Explicació individual: **He fet una revisió final de la pràctica i he comprovat el funcionament del projecte i la documentació abans del lliurament.**
- Ús d'IA, si n'hi ha hagut: **L'he utilitzat per si algun dels codis tenia algun error. **

## Proves que hem de poder repetir

| Cas que comprovem | Dades o condicions inicials | Resultat observat | Evidència |
| --- | --- | --- | --- |
| Arrencada del projecte | Eclipse i Maven | Esquema inicialitzat i inventari obert | Missatge d'inicialització |
| Operació de modificació | Producte existent, estoc 0 i després superior a 0 | Estoc actualitzat i disponibilitat modificada | ISSUE-05 |
| Consulta de dades | Consola H2 | Dues taules, àlies registrat i tres productes sense duplicats | Comprovació descrita a la ISSUE-03 |
| Cas d'error controlat | URL incorrecta, nom buit, producte duplicat i preu no numèric | Missatges d'error i recuperació posterior | ISSUE-11 |
| Operació agrupada o transacció | Canvi d'estoc vàlid i error controlat després de l'actualització | Commit amb historial, rollback sense canvis i autoCommit restaurat | ISSUE-09 |
| Procediment amb paràmetres | Estoc 3, 5 i -1 | Alerta, sense alerta i error respectivament | ISSUE-10 |
| Inserció de productes | Producte vàlid i dades incorrectes | Inserció correcta i errors de validació | [img/ISSUE-04](img/ISSUE-04) |
| Eliminació de productes | Producte SSD 1TB | Producte eliminat de la taula | ISSUE-06 |
| Consulta d'inventari | Inventari i cerca per nom | Dades recuperades com a objectes Product | ISSUE-07 |

## Decisions i dubtes de l'equip

| Data | *Issue* | Decisió o dubte | Com s'ha resolt | Referència |
| --- | --- | --- | --- | --- |
| 2026-11-23 | RA2-ISSUE-03 | Evitar duplicats | 'IF NOT EXISTS' i seed només amb la taula buida | [19a68f4](https://github.com/HugoLimoPasc/ComputerCenterShop_v1_javafx_starter_HLNDYN/commit/19a68f4) |
| 2026-11-23 | RA2-ISSUE-03 | Error de càrrega JavaFX | Eliminat 'columnResizePolicy' de 'ShopView.fxml' durant les proves | Arrencada correcta |
| 2026-11-24 | RA2-ISSUE-03 | H2 no troba la classe Java de l'àlies | Registre verificat amb 'SCRIPT NODATA'; execució comprovada posteriorment a la ISSUE-10 | Comprovació descrita a la ISSUE-03 |
| — | RA2-ISSUE-04 | Evitar dades incorrectes | Validacions i PreparedStatement | ISSUE-04 |
| — | RA2-ISSUE-05 | Actualitzar disponibilitat | Actualitzar stock i available en una consulta | ISSUE-05 |
| — | RA2-ISSUE-07 | Convertir resultats en objectes | mapProduct() i ResultSet | ISSUE-07 |
| — | RA2-ISSUE-08 | Tancar recursos JDBC | try-with-resources i disconnect() | ISSUE-08 |
| — | RA2-ISSUE-09 | Evitar canvis parcials | Commit, rollback i restauració d'autoCommit | ISSUE-09 |
| — | RA2-ISSUE-10 | Consultar el límit d'estoc | CallableStatement i àlies STOCK_ALERT_LIMIT | ISSUE-10 |
| — | RA2-ISSUE-11 | Gestionar errors de connexió i operacions | Excepcions amb missatges clars i conservació de la causa | ISSUE-11 |


## Ús responsable d'IA

El nivell previst és **IA-1**: podeu usar eines d'IA com a suport per entendre conceptes, formular hipòtesis o revisar una explicació. No substitueixen les proves del projecte ni l'explicació individual.

Si n'heu fet ús, anoteu a l'*issue* corresponent què heu preguntat, què heu contrastat amb el projecte i quina decisió final heu pres. No enganxeu una resposta d'IA com si fos una prova de funcionament.

## Abans de donar la pràctica per preparada

- [x] Els *issues* P0 tenen un resultat comprovat o una incidència explicada.
- [x] El repositori conté *commits* que permeten seguir el treball de l'equip.
- [x] Les proves de funcionament tenen evidències enllaçades.
- [x] Les decisions sobre connector, consultes, recursos, transaccions i procediments estan explicades amb paraules pròpies.
- [x] Tots els integrants poden defensar individualment les decisions tècniques del repositori.
- [x] El README no inclou solucions copiades ni contingut fora de l'abast de RA2.

---

*Aquesta plantilla és un suport per documentar el treball. El que acredita el procés és el repositori de l'equip, amb els seus canvis, proves, decisions i explicacions.*
