Imagine a seguinte situação:

> _'No dia 20 de agosto de 2025, um grupo de pesquisadores do PELD Iguaçu foi até a parcela X, localizada na trilha Monitora, no módulo Foz. Essa expedição durou até o dia 22 de agosto de 2025'._

Essa frase traz duas informações centrais:

**Onde (espacial):** a expedição foi na parcela X, que fica na trilha Monitora, dentro do módulo Foz, no PARNA Iguaçu.

**Quando (temporal):** o trabalho começou em 20/08/2025 e terminou em 22/08/2025.

Esses dois elementos, espaço e tempo, são indispensáveis. Sem eles, uma ocorrência (como encontrar uma espécie) perde o contexto.


***

# 1. Local (Location)

O Location descreve o onde.
No nosso exemplo, o local oficial é a parcela X.

**locationID:** é o código único dessa parcela. Ele segue um padrão de combinações: sítio (S), módulo (M), trilha (T), parcela (X), e ponto (Y). Exemplo:
LOC:S001:M001:T001:X0100
Se em vez da parcela toda fosse apenas um ponto específico, o código teria mais um nível (ex.: Y010), mas no exemplo acima ficamos na escala da parcela.



***
# 2. Tabela com as localidades do PELD

Mas eu precisarei criar um código toda vez que farei uma coleta? 
A resposta é não, para facilitar o preenchimento dos dados pelos pesquisadores, a equipe de ciência de dados do PELD Iguaçu, desenvolveu uma planilha com todos LocationID's (Identificadores de Localização) do PELD Iguaçu. [Acesse a planilha (ou, codebook) clicando aqui](https://docs.google.com/spreadsheets/d/1C6n_mi8AeQnCBm1tJsYVuEntleq6rtEzALq7ZoujmR4/edit?usp=sharing)


***
# 3. Regras gerais

**Pode**:
a. Repetir o mesmo _locationID_ para várias coletas (crie novos _eventID_ para cada dia/intervalo).


**Não pode**:
a. Mudar um _locationID_ já usado em dados publicados (_se precisar corrigir, crie um novo e avise o responsável_).
b. Deixar de preencher o _parentLocationID_ (ele é obrigatório para manter a “árvore”).
c. Colocar '/' no eventID.
d. Inventar códigos: se não achar no codebook, peça criação ao responsável.


***
# Dúvidas comuns (FAQ)

**“Não sei o código da trilha/parcela.”**
Procure no codebook. Se não existir, peça para o responsável criar (não invente).

**“Registrei um ponto medido com 10 m desde o marco 0.”**
Conforme a metodologia RAPELD, utilize apenas os pontos definidos no codebook.

**“Posso reaproveitar um código antigo?”**
Não. Códigos não são reciclados. Se algo mudou, crie um novo.