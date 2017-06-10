# Exercício – Implantação de Catálogo de Bens e Serviços   
   
A equipe de TI do Hospital XIX de Dezembro planeja implantar um novo sistema de Catálogo de Bens e Serviços (CBS).   
O CBS é uma base de informação que contém os produtos e serviços disponíveis para aquisição pelas diversas áreas do hospital. Criar um sistema de catálogo de bens e serviços ajuda na padronização dos processos de compras, gerando agilidade, controle, diminuição de custos e qualidade no processo.   
Com ajuda do CBS, ao iniciar um processo de compra, o comprador identifica rapidamente sem necessidade de consulta ao mercado, quais são os padrões disponíveis para aquisição de um determinado bem ou serviço. Por exemplo, na compra de algodão-hospitalar, o sistema informa que o mesmo é vendido em pacotes de 50g, 100g e 500g. O sistema também informa que os produtos são entregues em caixas de 10, 20 e 50 pacotes. E as caixas são disponibilizadas em fardos de 10, 20 e 50 caixas. Estas informações são úteis para planejamento do armazenamento e distribuição entre unidades de consumo.   
O sistema CBS colabora com outros sistemas incluindo:    
+ Sistema de Cadastro de Fornecedores    
+ Sistema de Compras   
+ Sistema de Acompanhamento de Preços   
+ Sistema de Patrimônio   
+ E outros   
   
## Base de Dados Inicial   
Além do sistema de software, uma equipe da área administrativa será responsável pelo levantamento histórico das aquisições considerando o último ano fiscal, a fim de prover uma base inicial de dados para abastecer o CBS.
   
## User-eXperience   
Uma agência foi contratada para desenvolver a interface de usuário do sistema. Um cronograma com datas foi fornecido pelo GP da agência responsável pelo serviço.      
![cronograma agência UX](https://github.com/gp-ti/knowledge/blob/master/cbs-ux.png)

Figura 1 - Cronograma UX    
    
## Funcionalidades    
As principais funcionalidades do sistema são:    
1. Cadastro de padrões de armazenamento: Família, Grupos e Subgrupos    
        Exemplo:    
             Cadeira – Família: Bem, Grupo: Móvel, Subgrupo: Equipamento de Escritório    
             Serviço de Limpesa de Cortinas e Percianas– Família: Serviço, Grupo: Serviço de Limpeza, Subgrupo: Serviço de Limpeza de Cortinas
2. Cadastro de Padrões Descritivos:    
        Os padrões descritivos indicam se o bem:
i.	é estocável,
ii.	é perecível
iii.	possui controle de lote
iv.	requer armazenagem especial
v.	requer inspeção
vi.	requer manipulação especial
vii.	etc
b.	Os padrões descritivos indicam se o serviço:
i.	Gera bem;
ii.	Possui diferencial tecnológico
iii.	etc
3.	Fluxo de trabalho do registro de bens e serviços
4.	Fluxo de trabalho da consulta ao catálogo
5.	Relatórios
6.	Perfis de Acesso dos usuários
a.	O sistema proverá sua própria interface para cadastro de usuários e perfis, assim como proverá relatórios de acesso por usuários.
7.	O sistema deverá ser provedor de WebServices para consulta a sua base por outros sistemas.
Expectativas
A equipe técnica gostaria de trabalhar utilizando uma metodologia ágil, de forma a poder controlar seu próprio desenvolvimento. A área de negócio está receosa de usar uma técnica sem a garantia do cumprimento de um escopo e prazo.
Dicas de Planejamento
Dica 1:
O processo de planejamento é um processo de construção de um consenso: Para obter consenso é importante que as partes (inclusive você) estejam dispostas a mudarem suas posições e idéias.
Dica 2:
Produza e distribua entre as partes documentos, diagramas, gráficos que ajudem a criar uma visão do escopo do trabalho e a construir um entendimento comum entre as partes. Diferencie o escopo do trabalho do escopo do produto. Referencie todas as partes envolvidas num resultado do escopo do trabalho, não mantenha exclusivamente com a sua equipe.
Dica 3:
Utilize os conceitos do Lean Production e Método Toyota de Produção para evitar os desperdícios (MUDA):
•	Desperdício por Estoque (Inventory):
o	Não deixe acumular trabalho sem validação: o mais rápido possível que um produto do escopo do trabalho termine, deve ser validado. 
•	Desperdício por Movimento:
o	O trabalhador não deve precisar de informações durante a execução de uma parte do trabalho (o que leva ele a se movimentar e buscar informações que não lhe foram entregues previamente). Defina para cada parte do escopo do trabalho o conjunto de insumos necessários para sua realização.

WBS
O Manual de Engenharia da NASA aponta os três principais erros no desenvolvimento de uma WBS:
Common Errors in Developing a WBS 
There are three common errors found in WBSs. 
Error 1: The WBS describes functions, not products. This makes the project manager the only one formally responsible for products.
Error 2: The WBS has branch points that are not consistent with how the WBS elements will be integrated. For instance, in a flight operations system with a distributed architecture, there is typically software associated with hardware items that will be integrated and verified at lower levels of a WBS. It would then be inappropriate to separate hardware and software as if they were separate systems to be integrated at the system level. This would make it difficult to assign accountability for integration and to identify the costs of integrating and testing components of a system. 
Error 3: The WBS is inconsistent with the PBS. This makes it possible that the PBS will not be fully implemented and generally complicates the management process

Princípios Ágeis:
Meu princípio ágil favorito:
Simplicity – the art of maximizing the amount of work not done – is essential.
