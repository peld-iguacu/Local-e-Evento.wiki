# **O que é um EventID?**

De acordo com o padrão Darwin Core (DwC), um evento é uma ação que ocorre em um determinado local em um período específico de tempo ([TDWG, 2023](http://rs.tdwg.org/dwc/terms/Event)). Nesse sentido, um evento deverá ser composto por dois principais elementos, uma localização (LocationID) e um período de tempo. Em outras palavras, o EventID é a forma padronizada de registrar “o que aconteceu, em qual local e em qual período".


***

# **Construindo um EventID**

A estrutura de um evento segue sempre o mesmo raciocínio:
* começamos com o locationID, que representa a parcela ou o ponto onde ocorreu a coleta,
* e adicionamos as datas de início e fim da atividade.

Exemplo: `EVT:<locationID>:DYYYYMMDD_DYYYYMMDD`

Assim, se uma coleta aconteceu na parcela X0100, na trilha Monitora (T001), entre 20 e 22 de agosto de 2025, o EventID seria:
`EVT:LOC:S001:M001:T001:X0100:D20250820_D20250823`

(Lembrando que, em **ISO 8601**, a data final é sempre “exclusiva”, ou seja, o intervalo 20/08–23/08 cobre os dias 20, 21 e 22.)

***

# **Hierarquia dos eventos**

Eventos não existem isolados: eles estão organizados de forma hierárquica. No PELD Iguaçu, essa hierarquia reflete a própria estrutura espacial do projeto:

* Sítio (PARNA Iguaçu)
> * Módulo (ex.: Foz do Iguaçu)
> > * Trilha (ex.: Monitora)
> > > * Parcela (ex.: X0100)
> > > > * Ponto (ex.: Y010, 10 m dentro da parcela)

Isso significa que uma coleta feita em um ponto precisa estar vinculada a uma parcela, e a parcela, por sua vez, a uma trilha.

Dentro do PELD Iguaçu, a organização espacial se subdivide em três módulos: Foz do Iguaçu, São Miguel do Iguaçu e Céu Azul. Cada módulo, por sua vez, contém quinze parcelas, e, dentro de cada parcela, são estabelecidos vinte e cinco pontos amostrais (Figura 2).

Figura 1 - Módulos, parcelas e pontos do PELD Iguaçu
<img width="2415" height="250" alt="PPBio Mata Atlântica (2)" src="https://github.com/user-attachments/assets/9bb402fb-0c47-45b7-a2b1-18e769a1a857" />

Perceba, portanto, que o PELD Iguaçu está inserido em uma estrutura hierárquica maior, composta por diferentes níveis organizacionais, do PPBio MA até os pontos amostrais. Essa estrutura garante padronização metodológica e possibilita a integração dos dados entre múltiplas escalas espaciais e projetos de pesquisa.

# Como usar o parentEventID

O campo parentEventID serve justamente para indicar quem é o “pai” de um evento.
Se o evento for em parcela inteira: o parentEventID é a trilha.
`locationID = LOC:S001:M001:T001:X0100
parentEventID = LOC:S001:M001:T001`

Se o evento for em um ponto específico: o parentEventID é a parcela.
`locationID = LOC:S001:M001:T001:X0100:Y010
parentEventID = LOC:S001:M001:T001:X0100`

Se for uma coleta ao longo da parcela, sem ponto fixo: use só o módulo e a parcela.

# Conclusão

Assim, ao preencher sua tabela de eventos, basta lembrar:
* locationID = o onde,
* eventDate = o quando,
* eventID = locationID + período,
* parentEventID = o nível imediatamente acima na hierarquia