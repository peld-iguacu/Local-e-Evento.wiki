# **O que é um EventID?**

Conforme o padrão Darwin Core (DwC), um evento seria uma ação que ocorre em um determinado local em algum momento ([TDWG, 2023](http://rs.tdwg.org/dwc/terms/Event)). Nesse sentido, um evento deverá ser composto por dois principais elementos, uma localização (LocationID) e um período de tempo. 


***

# **Construindo um EventID**

Agora que conhecemos o que é um evento, agora temos que entender a estrutura de uma tabela de eventos. 

***

# **Hierarquia dos eventos**

Agora que compreendemos como construir a tabela EventID, é necessário avançar para um aspecto conceitualmente mais complexo: a hierarquia dos eventos. Mas afinal, existe uma hierarquia entre os eventos? Sim. Nos sítios vinculados às Pesquisas Ecológicas de Longa Duração (PELD), os eventos são organizados de forma estruturalmente hierarquizada, especialmente quando consideramos que cada pesquisa (como a sua, por exemplo) integra um projeto maior, composto por centenas de outras pesquisas inter-relacionadas.

Figura 1 - Hierarquia dos eventos no âmbito do PELD Iguaçu
<img width="1526" height="749" alt="PPBio Mata Atlântica (1)" src="https://github.com/user-attachments/assets/e7c8fa18-e0ff-41ab-9598-ff23c41b5f5f" />

A Figura 1 ilustra essa hierarquia de maneira clara. No topo da estrutura encontra-se o Programa de Pesquisas em Biodiversidade da Mata Atlântica (PPBio MA), que engloba diversos sítios de PELD distribuídos pela região. Entre esses sítios está o PELD Iguaçu, do qual sua pesquisa faz parte, posicionado logo abaixo do PPBio MA.

Dentro do PELD Iguaçu, a organização espacial se subdivide em três módulos: Foz do Iguaçu, São Miguel do Iguaçu e Céu Azul. Cada módulo, por sua vez, contém quinze parcelas, e, dentro de cada parcela, são estabelecidos vinte e cinco pontos amostrais.

Perceba, portanto, que o PELD Iguaçu está inserido em uma estrutura hierárquica maior, composta por diferentes níveis organizacionais, do PPBio MA até os pontos amostrais. Essa estrutura garante padronização metodológica e possibilita a integração dos dados entre múltiplas escalas espaciais e projetos de pesquisa.

## E ok, mas como isso se aplicaria na minha tabela de eventos?
Lembra que na seção anterior falamos da estrutura da tabela, e que mencionamos o parentEventID? 
