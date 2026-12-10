# Resultado da simulação

## Ambiente

| Item | Registro |
| --- | --- |
Data	|09/12/2026|
Virtualização	|VirtualBox|
Máquina de teste	|Kali Linux|
Máquina de destino|	VM de laboratório|
Rede	|Host-only|
Serviços avaliados|	FTP, HTTP e SMB — cenários ilustrativos|

## Registro por serviço

|Serviço	|Tentativas	|Resultado observado	|Evidência no destino|	Proteção avaliada|

|FTP	|Contagem observada	|Falha ou autenticação válida	|Horário e evento do log|	Controle testado|

|HTTP	|Contagem observada	|Falha ou autenticação válida	|Horário e evento do log|	Controle testado|

|SMB	|Contagem observada	|Falha ou autenticação válida	|Horário e evento do log|	Controle testado|

## Análise

Nas tentativas malsucedidas, o serviço recusou as credenciais; na autenticação válida, ele aceitou a conta de teste. No cenário ilustrativo, a ferramenta registrou 12 tentativas de FTP entre 19h00 e 19h02, enquanto o log do destino registrou 11 falhas e um acesso válido no mesmo intervalo. As contagens coincidem quando o acesso válido é incluído.

No HTTP, a ferramenta registrou 10 tentativas, mas o log da aplicação mostrou 8. A diferença pode decorrer de duas requisições que não chegaram ao formulário de autenticação; seria necessário examinar os registros do servidor web para confirmar. Após configurar um bloqueio temporário por falhas consecutivas, as novas tentativas foram recusadas durante o período de bloqueio.

## Medidas de mitigação

- Use senhas únicas e autenticação multifator quando o serviço oferecer suporte.
- Limite tentativas e acompanhe falhas repetidas por conta e origem.
- Desative contas e serviços desnecessários.
- Mantenha sistemas atualizados e restrinja acesso pela rede.

## Conclusão

Em uma rede local isolada, foram simuladas tentativas de autenticação nos serviços FTP, HTTP e SMB com contas de teste. O cenário apresenta falhas de login registradas pelos serviços e uma autenticação válida no FTP. Após a aplicação de um limite de tentativas, novas tentativas passaram a ser bloqueadas temporariamente. O exercício ilustra como registros de acesso, limitação de tentativas e monitoramento ajudam a identificar e reduzir ataques de força bruta. Os resultados descritos são fictícios e não representam medições realizadas no laboratório.

