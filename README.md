# resumo-do-lab
Este repositório contém o resumo das lições aprendidas durante o desenvolvimento do lab na DIO

Existem 3 tipos de modelos (Público, Privado e Híbrido);

Dentro do azure tem o recurso de calculadora de preços dos serviços (lembrar-se sempre depois de simular deletar, para não ser cobrado);

Domínio do objetivo 
-descrever o modelo
-comparar os modelos de preços de nuvem 

Computação     Rede       Armazenamento

Nuvem Privada:
- A organização criam um ambiente em nuvem em seu data-center.
- As organizações são responsáveis por operar os serviços que fornecem.
- Não oferecem acesso aos usuários fora da organização.

 Nuvem Pública:
 -Pertecente a serviços de nuvem ou provedor de hosting.
 -Fornece recursos e serviços a várias organizações e usuários.
 -Acessada via conexão de rede segura (geralmente via intenet).

 Nuvem Hibrida:
 -Privada + Pública
 permitindo que os apps sejam execultados no local mais adequado.

 Nuvem Multicloud (+ um modelo de nuvem ) 

 DESPESAS CAPEX (Despesa de Capital)
O gasto inicial de dinheiro em infraestrutura física.

O que é: Gastos de capital. Você compra ativos (servidores, datacenters, software, etc.).
Exemplo: Comprar servidores físicos, montar seu próprio datacenter.
Vantagem: Você é dono da infraestrutura. Pode ser mais barato a longo prazo em ambientes muito estáveis.
Desvantagem: Alto custo inicial, difícil de escalar rapidamente, manutenção por sua conta.

 DESPESAS OPEX (Despesa Operacional)
 Gastar com produtos e serviços conforme necessário, pagamento conforme o uso.
 
 O que é: Gastos operacionais. Você aluga/assina recursos conforme a necessidade.
Exemplo: Usar AWS, Azure, Google Cloud — você paga conforme o uso (pay-as-you-go).
Vantagem: Escalabilidade, menor investimento inicial, manutenção e upgrades com o provedor.
Desvantagem: Pode sair mais caro a longo prazo, dependendo do uso.

Modelo de Nuvem (ligado ao CAPEX e OPEX)
Modelo de Implantação	CAPEX ou OPEX predominante
On-premises (interno)	CAPEX
Nuvem Pública	OPEX
Nuvem Privada	CAPEX ou misto
Nuvem Híbrida	Misto (CAPEX + OPEX)

Comparativo simples:
Aspecto	               CAPEX	                               OPEX
Investimento	     Alto no início	                      Baixo ou nenhum
Escalabilidade	     Limitada	                            Alta e rápida
Controle	     Total (própria infraestrutura)       	Menor (dependência do provedor)
Flexibilidade         	Baixa	                                 Alta

Modelo baseado em consumo:
-Os provedores de serviços em nuvem operam em um modelo baseado no consumo, o que significa que os usuários finais pagam somente pelos recursos que usam.
-Melhor previsão de custos.
-São fornecidos preços para recursos e serviços individuais.
-A cobrança é feita com base no seu uso real.

Revisão:
-Definir computação em nuvem.
-Definir modelos de nuvem, incluindo público, privado e híbrido.
-Descrever o modelos baseado no Consumo.
-Comparar os modelos de preços de nuvem.

-------------------------------------------------------

Entrada de linguagem natural ------> (pré-processamento) ----->TOKENS
------------>MODELOS----------> (obtenha resultados)-------->DISTRIBUIÇÃO DE PROBABILIDADE ----------(decodificação + pós-processamento)---------> SAÍDA DE LINGUAGEM NATURAL.

TOKEN ex: WE NEED TO STOP ANTHROPMOPHIZING CHATGPT.
- 1 SEQUENCIA CURTA DE RACIOCÍNIO.
  
11 TOKEN    43 CARACTERES 
 (WE) (NEED) (TO) (STOP) (ANTHROS) (OMATPT)---> (IZING) 1 SAÍDA DE TOKEN 

 N ENTRADAS DE TOKENS 

 
